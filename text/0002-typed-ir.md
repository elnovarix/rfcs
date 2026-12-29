# 0002 · Source locations and typed control flow

Draft

The current frontend checks expressions before erasing bool into u32. A second verifier should catch mistakes during lowering. For example, an if with a u32 test must fail even when a constant false outer branch makes it unreachable.

Use an ordered function table. Each function has typed locals, an entry block, one u32 result and a source byte range. Blocks receive an ordered stack of u32 or bool types. Instructions carry a half-open source range and explicit operands. A comparison consumes two words and produces bool. A conditional transfer consumes bool and checks both successors. Only a store to a mutable live slot can follow initialization. A load requires initialization along every incoming edge.

Validate all targets, including dead blocks. Iterate the intersection of predecessor initialization sets to convergence. Reject invalid indices, fallthrough at function end and conflicting stack heights or types. Require a terminator in every block. Reject unsupported memory instructions until allocation lifetimes are specified.

A syntax tree alone keeps rich source structure but makes branch joins difficult to inspect. Full SSA adds phi nodes before a demonstrated need. Start with a typed stack and preserve existing source. Do not accept serialized IR from untrusted sources. Bound work by function and block limits. First compare old and new emission on the corpus. Keep the existing path available until invalid-join fixtures and native output agree.
