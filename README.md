# Building the Docker file locally:
```bash
docker build -t ruby-base .
docker run -it ruby-base /bin/bash

Specific versions
 docker build --build-arg RUBY_VERSION=3.4.9 --build-arg NODE_MAJOR=22 --build-arg YARN_VERSION=4.16.0 -t library/ruby-3.4.9-node-22-yarn-4.16.0 .
```

# Publishing a new image for other apps to use:
- Make the required changes (e.g. update Ruby or Yarn)
- Commit, push and let CI build and publish.

# Otherwise
CircleCI rebuilds and publishes both image variants from `main` to Harbor every two
weeks on Sunday at 04:15 UTC, pulling the latest base image and rebuilding without
cached layers. The workflow triggers weekly but skips alternate weeks. Trivy
separately scans the published images every two months and may rebuild them if
fixable OS vulnerabilities are found. These workflows do not create Git commits.

To rebuild sooner, rerun a non-scheduled build-and-push workflow from the CircleCI
project UI.

