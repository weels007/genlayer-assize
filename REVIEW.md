# What changed

`contracts/Assize.py`: `_is_loser` now requires the sender to be the filer or
contestant and not the winner, so an outsider cannot appeal; proven by
`tests/direct/test_ruling.py::test_only_the_loser_may_appeal` (one deployment per
ruling) and `::test_the_loser_still_may_appeal_inside_the_window`, and live by
`tests/integration/test_assize.py::_winner_cannot_appeal` (refused, credit,
withdrawn; Studio 20m58s, money paths 13m46s). Added a bounded refund:
`MAX_STALL_SECONDS` (2 days), `Case.stall_deadline`, `refund_stalled` for a
contested or appealed case past the deadline, each party its own money; proven by
`test_a_case_that_never_ruled_is_refunded_after_the_stall`,
`test_an_appealed_case_is_refunded_after_the_stall`, and new
`test_every_ruling_call_failing_still_refunds_the_case`,
`test_every_appeal_call_failing_still_refunds_the_case`. Chain time, so that case
runs in-memory (warped clock). Redeployed 0x1692…ad2d, revision 6560ebb7730a.
