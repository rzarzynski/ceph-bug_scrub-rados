The fix for bug 9217 seems to eliminate the chance to calculate op_w_rlat in eval_repop when data is applied in filestore. Or I missed any other code path to call log_op_stats to calculate op_w_rlat？
