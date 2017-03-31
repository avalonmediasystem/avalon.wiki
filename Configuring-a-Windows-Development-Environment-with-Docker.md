## Overview
I'm not the biggest fan of developing on a windows environment, but that's what I've got. I wanted to use docker, but didn't want to run all of my docker containers in a linux VM. SLOW! I'm offering this * **still in progress** * solution. It will take some advanced windows knowledge, such as environmental variables and PATH, but it works (so far).

I'm using MobaXterm(cygwin) as my shell environment inside windows. You can use cmd but I don't recommend it. To make MobaXterm grab the windows PATH my default, go to Settings->Configuration->Terminal then check the option "Use Windows PATH environment". After every change to the PATH variable, you have to restart MobaXterm so it can grab the new path. I'm leaving this out of the below instructions, so remember this!

## Installing Dependencies
### Docker
Install [Docker for Windows](https://download.docker.com/win/stable/InstallDocker.msi) and
[follow these instructions](https://docs.docker.com/engine/getstarted/step_one/#looking-for-troubleshooting-help).

### ffmpeg, mediainfo and git
#### ffmpeg
1. Download the static stable version of [ffmpeg](https://ffmpeg.zeranoe.com/builds/).
2. Extract it somewhere and add the bin folder to your path.
4. Try running ffmpeg -version to see if it works.

#### mediainfo (0.7.94)
1. Download the [CLI version](https://mediaarea.net/en/MediaInfo/Download/Windows)
2. Extract it somewhere and add the root folder to your path.
4. run mediainfo --version and see if it works.

#### git
1. Download [github for windows](http://windows.github.com/) or [the original commandline tool](https://git-scm.com/downloads) or just run apt-get install git in MobaXterm.
2. Install and make available in the command line however either one recommends. Remember to configure git before you push anything up.

### RubyInstaller for Windows
I installed 2.3.3 from [this download page](https://rubyinstaller.org/downloads/) during the install it has a handy option to automatically add to your PATH.
Or if you use MobaXterm, run apt-get install ruby.

note: I would have used rvm, but the windows support didn't look great.

## Setting up the Docker Containers
1. git clone https://github.com/avalonmediasystem/avalon-docker
2. cd avalon-docker
3. Compose your docker containers: docker-compose pull
4. Docker build

 ^--I had to pinpoint branch in the solr docker. The branch variable didn't work for some reason.
5. Start your docker containers: docker-compose up
