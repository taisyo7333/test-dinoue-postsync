# test-dinoue PostSync PipelineRun sample

ApplicationSet `postsync-pipelinerun` creates an Application for this repository.

1. Sync phase creates Namespace `test-dinoue-postsync`, ServiceAccount `test-dinoue-postsync`, and Pipeline `test-dinoue-postsync`.
2. PostSync Job `test-dinoue-postsync-run` runs `oc create` and starts a PipelineRun named `test-dinoue-postsync-<suffix>`.

Owner recorded on the Namespace: platform-team
