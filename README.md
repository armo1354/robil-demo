# RobiL: deploying and running an application

[![RobiL: four simulated cars driving the plan in Gazebo. Click to watch the demo.](preview.jpg)](https://armo1354.github.io/robil-demo/)

**Watch it here:** https://armo1354.github.io/robil-demo/. Step through it frame by frame, or let it play.

**Poster and leaflet:**
- Poster: https://armo1354.github.io/robil-demo/poster/ ([print version, A2 PDF](https://armo1354.github.io/robil-demo/poster/robil-poster-A2.pdf))
- Leaflet: https://armo1354.github.io/robil-demo/leaflet/ ([print version, A4 PDF](https://armo1354.github.io/robil-demo/leaflet/robil-leaflet-A4.pdf))

This 91-second explainer shows one application being deployed and run on RobiL: simpleintersection_app, with four simulated nanocars crossing an intersection together in Gazebo.

- **Left:** real screenshots of RobiL App's web page, taken around one run on 30 December 2026. Host names, IP addresses and user names are blurred.
- **Right:** a diagram of what happens inside at each step. RobiL App asks the RobiL Sim daemon to:
  - start the servers;
  - build and deploy the application;
  - run it, so that MATLAB plans and the cars drive the plan;
  - undeploy it when the run has ended.

The steps:
1. Setup.
2. Start the servers.
3. Deploy, including the build.
4. Run: MATLAB plans, then the cars drive.
5. Monitor and the ROS graph.
6. End and undeploy.
7. Stop the servers.

**What it is:** RobiL App and RobiL Sim as they are in December 2026. The run used simulated robots only. The server start and stop frames were taken in a restart after the run. RobiL also supports real robots, and other features are in development; they aren't shown here.

**Rights:** © 2026 University of Sussex and SVeCLab. All rights reserved. This repository holds only this demonstration page, the poster and the leaflet; it contains no RobiL source code. No licence is granted to copy or reuse the material.

**Who made it:** SVeCLab, the Smart Vehicles Control Laboratory at the University of Sussex.
- Web site, and to book a demonstration: https://www.sveclab.com/
- GitHub: https://github.com/armo1354
- YouTube: https://www.youtube.com/playlist?list=PL_rEmXIZ5jw46zbLOnLYqVnc9MbEjqj7D
