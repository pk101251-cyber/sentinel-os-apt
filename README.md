# Sentinel OS updates

Signed apt repository for Sentinel OS (suite `stable`, component `main`).
It is served by GitHub Pages and read by `sentinel-update` inside Sentinel OS. Nothing here is meant to be opened by hand.

Public key fingerprint (compare before trusting):

    74C1 A526 EFA4 9075 867A 61BB A037 93C4 4079 3864 

Connect an existing Sentinel OS install (one command each):

    /usr/lib/apt/apt-helper download-file https://pk101251-cyber.github.io/sentinel-os-apt/sentinel-update.asc sentinel-update.asc
    sudo sentinel-update configure https://pk101251-cyber.github.io/sentinel-os-apt sentinel-update.asc
