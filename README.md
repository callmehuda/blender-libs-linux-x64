# blender-libs-linux-x64

Host for the `lib/linux_x64` prebuilt dependency snapshot used by
[blender-android-gles](https://github.com/callmehuda/blender-android-gles) CI.

The library tree itself lives in the
[libs-v1 release asset](https://github.com/callmehuda/blender-libs-linux-x64/releases/tag/libs-v1)
(`linux_x64.tar.gz`), because several files exceed GitHub's 100 MB git limit.
It is a de-pointerized snapshot of
[lib-linux_x64](https://projects.blender.org/blender/lib-linux_x64) at commit
`e92f1a54a92c774fbeb0cf51c4652bc510d9a50a`, the commit recorded in the
blender tree's `lib/linux_x64` gitlink.
