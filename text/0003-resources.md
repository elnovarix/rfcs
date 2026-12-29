# 0003 · Resource ownership and cancellation

Draft

A file copy needs cleanup after a failed write. A server needs the same guarantee when a pending request is cancelled.

Give each open handle one owner. A move consumes the original binding. Borrowed views cannot escape the owning scope. Close in reverse acquisition order on normal return, error and cancellation. A close error accompanies the original failure. Reading a moved handle is a static error. Concurrent access requires an explicitly synchronized owner.

Cancellation is cooperative at documented suspension points. A parent waits for all scoped children before destroying shared data. Do not suspend while holding a lock. Bound outstanding tasks and reject excess work with a recoverable error.

Tracing cannot by itself guarantee timely closure. Shared reference counts can retain resource cycles. Keep handles separate from general values until a move checker exists. Existing programs do not own handles and need no migration.

Test acquisition failure, nested cleanup, repeated cancellation, child failure and leaked-handle counts with temporary files. Prototype deterministic single-threaded cleanup before adding a scheduler. Reject the design if cleanup can run twice or a borrow survives cancellation.
