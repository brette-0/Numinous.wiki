For starters here is a word of warning, the Linker Script Parsing is a major headache - if its not designed well then he who decides that should be the one to refactor it - for now it works.

The segment tree is searched breadth first, leaf nodes contribute to themselves accordingly to the parent information and where they find space around themselves they contribute to their parent. No node contributes to itself, each node contributes to the parent based on 'negative space' in the current node acting as child always. The function is recursive with zero limit, although I doubt anyone attempting anything productive will find an issue with the maximum recursion depth naturally.

The segments are sliced into regions in a flat topology such that each segment attached to a rule can pry at the segments to check for space, this way should preserve non-layered segment optimisations with our layered approach. In Linking, segments are flat but in parsing they are layered.

The theory of the code is simple, the code contains deferred error invocation for maximised context but that's the only real confusing part in terms of immediate legibility. A programmer with higher cognition than I might be able to stomach this part with more ease than I had. If you want to change linking you might be enticed to write an entirely new system.

```cs
globalOffset += activeOffset;
Segments = Segments.OrderBy(s => s.Value.offset).ToDictionary();
var contributed = 0L;

foreach (var seg in Segments.Enumerate()) {
   var (err, contribution) = seg.Element.Value.Split(ref activeOffset, this, seg.Index);
   if (err is not null) {
      // it means a child process has failed, return with null (error escaping)
      return ((err.Value.ctx, $"{seg.Element.Key}.{err.Value.dbgname}"), 0L);;
   }
}
```

The above calculates the `globalOffset` of a segment based on the `activeOffset` which is passed as reference through each invoke and is used to track the current 'working offset' when reading the tree. To note, `globalOffset` is per top level segment as each top level segment is treated as an entirely different space in hardware and therefore is not shared in space systematically in the linker. 

The segments are ordered by offset, but a good programmer should already have done this. It's required to prevent 'SegmentOffsetUnusable' Errors.
Children are of course split first as its breath-first processing, any error information takes into account the names of segments that lead to it for maximised error context.

```cs
// ensure that local (child) offset can reside in parent
if (parent is not null && offset > parent.width) {
   // error, offset begins outside of parent's containment
   return ((fp, name) => new Terminal.ErrorContext {
      ErrorLevel      = ErrorLevels.ERROR,
      ErrorType       = ErrorTypes.LinkerError,
      DecodingPhase   = DecodingPhases.LINKER_INIT,
      Message         = Language.Language.Errors[(Program.ActiveLanguage, ErrorNames.SegmentOffsetTooHigh)]([name, offset, offset - parent.width]),
      LineNumber      = -1,
      StepNumber      = 0,
      ContextFileName = fp,
      Context = () => string.Empty
   }, string.Empty);
}
```

Non top level segments must be able to lay within their parents segment, if they cannot there is a problem. This one is trivial to explain.

```cs
// add parent (negative space)
            var offsetDelta = (parent?.globalOffset ?? 0) + offset - activeOffset;

            switch (offsetDelta) {
                case < 0 when nchild > 0:
                    // error offset has been used
                    return ((fp, name) => new Terminal.ErrorContext {
                        ErrorLevel      = ErrorLevels.ERROR,
                        ErrorType       = ErrorTypes.LinkerError,
                        DecodingPhase   = DecodingPhases.LINKER_INIT,
                        Message         = Language.Language.Errors[(Program.ActiveLanguage, ErrorNames.SegmentOffsetUnusable)]([name, offset, Math.Abs(offsetDelta)]),
                        LineNumber      = -1,
                        StepNumber      = 0,
                        ContextFileName = fp,
                        Context = () => string.Empty
                    }, string.Empty);
                
                case > 0 when parent is not null:
                    // leading data
                    parent.Slices.Add(new Slice(
                        activeOffset,
                        offsetDelta
                    ));
                
                    activeOffset += offsetDelta;
                    break;
            }
```

This part took a while, when there is 'leading bytes' till the next segment (or first) we allocate that space to the parent. If there is no parent there is no allocation - what a non zero offset for a top level segment means I do not really know yet. I've allowed offset for dynamics to refer to the 'address' for the memory as there is no difference in this case. The only reason address and offset is different for statics is for hardware anonymous banking such that physical location of banks does not directly correspond to address in CPU space for execution. If there is hardware anonymous volatile memory banking then each volatile memory bank should be its own top level, this has an intrinsic relationship with CPU space.

Where, however, we are a child node of a series we must check if our requested offset relative to the parent is possible given the previously provided segment. This does not apply to top levels as they are considered different regions of hardware physically.

```cs
// check if we can fit within parent (active node)
if (parent is not null && activeOffset + width > parent.globalOffset + parent.width) {
// error, this node exceeds the size of the parent
var activeOffsetDereference = activeOffset;
return ((fp, name) => new Terminal.ErrorContext {
      ErrorLevel      = ErrorLevels.ERROR,
      ErrorType       = ErrorTypes.LinkerError,
      DecodingPhase   = DecodingPhases.LINKER_INIT,
      Message         = Language.Language.Errors[(Program.ActiveLanguage, ErrorNames.SegmentTooLarge)]([name, width, activeOffsetDereference + width - parent.globalOffset + parent.width]),
      LineNumber      = -1,
      StepNumber      = 0,
      ContextFileName = fp,
      Context = () => string.Empty
   }, string.Empty);
}
```

This one is simple, simply checking if we can fit the segment requested into the parent based on the space it has left through calculation. Parents do not need to consider this.

```cs
// add self (positive space - leaf node)
if (Segments.Count is 0) {
   Slices.Add(new Slice(activeOffset, width));
   activeOffset += width;
}
```

Only leaf nodes contribute themselves because they do not need to consider what negative space they may occupy surrounding their children.

```cs
// add trail negative space (parent node)
if (parent is not null && this == parent.Segments.ElementAt(^1).Value && activeOffset != parent.globalOffset + parent.width) {
   parent.Slices.Add(new Slice(
      activeOffset,
      parent.globalOffset + parent.width - activeOffset
   ));

   activeOffset =  parent.globalOffset + parent.width;
}

return null;
```

The final task is for the child to acknowledge that because it is the last child it is in charge of attributing the parent to the space following itself.

That's it, that's splitting the linker script.