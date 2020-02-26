# Preface
I like Go. I think Go is a good tool to have in the your toolbox. I also think competition is good,
and challenging the status quo is good.

However, a fact based, constructive criticism is also good.

I admire the people working on Go, and that's exactly the reason I wish to show problems I've seen
during the years.

## Who am I?

I'm the author of Go proxy. I'm avid Go user, who followed it since before 1.0.
While I'm not a Go expert by any means, I think I have some perspective.

# Criticism

## Root Cause

The main problem I've seen through the years, is, instead of adopting
solid ideas from other languages, Go design kept re-inventing ideas, with
(in my view) weak justification.

Had other ideas been adopted verbatim. More effort could be used for other
language features, or the admirable standard library.

## Examples

Following my own advice, I'll try not to rewrite the criticism, but to give references
to others who explained those much better than I did.

### Implementation Issues

#### Toolchain

While I'd avoid the tone and the provocative title, the main point of this
[blog post](http://dtrace.org/blogs/wesolows/2014/12/29/golang-is-trash/) remains.
Reinventing the entire C toolchain, has costs, which we still pay to this day.

Have a third party IR have been chosen, we would have much better codegen now.