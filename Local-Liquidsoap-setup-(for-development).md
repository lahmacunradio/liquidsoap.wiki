1. Build Liquidsoap image (w/ Icecast) by running something like `docker build -t liquidsoap-local:2.0.0-beta2  -f Dockerfile .`
   * Note: you need to be in the directory where our Liquidsoap Dockerfile is located (currently on a development branch [here](https://github.com/mmmnmnm/lahmacun/blob/dev/%23422-standalone-liquidsoap-env/liquidsoap/docker-azuracast-radio-main/Dockerfile)).
   * Note: you may want to change the commit of Liquidsoap you want to use [here](https://github.com/mmmnmnm/lahmacun/blob/26b1b8014f6d2b896f2b481902c7b13033b1cde6/liquidsoap/docker-azuracast-radio-main/Dockerfile#L46) (again, on a branch). Currently, it's the `2.0.0-beta2` tagged commit. 
1. Run image built in step 1 and bind mount your Liquidsoap configuration file, e.g., by `docker run -v ~/lahmacun_github/lahmacun/azuracast/liquidsoap_custom.liq:/var/azuracast/liquidsoap_custom.liq -it --user=azuracast --entrypoint /bin/bash liquidsoap-local:2.0.0-beta2`
   * Note: you can now edit the Liquidsoap configuration file on your host machine and the changed will be reflected in the Liquidsoap image too. 
   * Note: the `azuracast` user is required by Azuracast (which uses this image in our radio stack) and the Liquidsoap image is built using this user. 
1. Run the Liquidsoap configuration file by `liquidsoap ~/liquidsoap_custom.liq`.   

