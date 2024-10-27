You will likely reduce turnaround time if you can break up jobs into small pieces. That is, it is easier for the cluster to schedule many small jobs rather than a few large jobs. For example, rather than request one block of 32 cores for 24 hours, you will find your jobs scheduled more quickly if you request 96 separate blocks of 4 cores for 2 hours each.

LSF arrays can help you accomplish this.