    FATAL: SetFlags: Bad option: --project_output=true
    ERROR: FstHeader::Read: Bad FST header: fstproject --project_output=true data/hethong/lang/G.fst |. Magic number not matched. Got: 0
    ERROR (lattice-lmrescore[5.5.0~1-d9ab]:ReadFstKaldi():kaldi-fst-io.cc:35) Reading FST: error reading FST header from 'fstproject --project_output=true data/hethong/lang/G.fst |'

有issue: https://github.com/kaldi-asr/kaldi/issues/4565

先用更新前ê 6f6139300b448e9ffc5abb04f2028928404be55c(2021-before-openfst-1.7.6)

```
commit 5ccce55e04a59f0e5d0e400ef31f008e5940fa07
Author: Yuriy Chernyshov <thegeorg@yandex-team.com>
Date:   Thu Feb 23 21:24:18 2023 +0300

    Support openfst-1.8.1

commit e460d8a921209190568f6e5d11226d00377034d8
Author: Yuriy Chernyshov <thegeorg@yandex-team.com>
Date:   Thu Feb 23 21:24:12 2023 +0300

    Support openfst-1.8.0

commit 3f170d4d78584dfaf584d21ecddb020a73055853
Author: Yuriy Chernyshov <thegeorg@yandex-team.com>
Date:   Thu Feb 23 21:23:57 2023 +0300

    Support openfst-1.7.6

commit 6f6139300b448e9ffc5abb04f2028928404be55c
Merge: 67548a31c 816d43845
Author: Daniel Povey <dpovey@gmail.com>
Date:   Wed Jul 24 02:52:37 2024 +0800

    Merge pull request #4924 from jtrmal/python_and_apple
```