I had some issues with generating HTML reports from the command line build.
No worries, the EclEmma plugin for Eclipse SDK works great for plugin projects.

Install EclEmma plugin into Eclipse SDK: https://www.eclemma.org/installation.html

We have two batches of tests - SDK and Core.
We cannot combine the coverage, but that is ok.
Each project should stand alone with coverage, even though the SDK is tested heavily when running the Core tests.

This page explains it: https://www.eclemma.org/userdoc/launching.html

When running the Core tests, filter out the SDK classes.
When running the SDK tests, filter out the Core classes.