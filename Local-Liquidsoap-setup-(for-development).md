1. **Build** Liquidsoap image (w/ Icecast) by running something like `docker build -t liquidsoap-local:2.0.0-beta2  -f Dockerfile .`
   * Note: you need to be in the directory where our Liquidsoap Dockerfile is located (currently on a development branch [here](https://github.com/mmmnmnm/lahmacun/blob/dev/%23422-standalone-liquidsoap-env/liquidsoap/docker-azuracast-radio-main/Dockerfile)).
   * Note: you may want to change the commit of Liquidsoap you want to use [here](https://github.com/mmmnmnm/lahmacun/blob/26b1b8014f6d2b896f2b481902c7b13033b1cde6/liquidsoap/docker-azuracast-radio-main/Dockerfile#L46) (again, on a branch). Currently, it's the `2.0.0-beta2` tagged commit. 
1. **Run image** built in step 1 and bind mount your Liquidsoap configuration file.
   * Note: you can now edit the Liquidsoap configuration file on your host machine and the changed will be reflected in the Liquidsoap image too. You can find a test Liquidsoap configuration at `/azuracast/test/liquidsoap_custom_delay_example.liq`.  
   * Note: the `azuracast` user is required by Azuracast (which uses this image in our radio stack) and the Liquidsoap image is built using this user. 
   * For tests including an **output Icecast server** add e.g. `-p 127.0.0.1:8000:8000/tcp` in the run image command to listen to the audio stream at `http://127.0.0.1:8000/radio.mp3` on your host machine.
   * For tests including a **live source** e.g. via Butt (Icecast client) add another port e.g. `-p 127.0.0.1:8005:8005/tcp` and set up an `input.harbor` for this port. 
   * Note: you may want to use **actual playlists and actual files** for your tests. Playlists (`m3u`) look something this on the inside: `annotate:title="48",artist="Sub Burek",duration="3450.",song_id="e04b843cdcf58479cd500905e31b311e",media_id="1992",liq_amplify="0.dBdB",playlist_id="2":/var/azuracast/stations/lahmacun_radio/media/sub_burek-48.mp3`. You can create some playlists and audio files locally (typically under `./stations/lahmacun_radio/playlists` and `./stations/lahmacun_radio/media` resp.) and mount them into the container. 
   * A **full-fledged docker run command** example can be this: `docker run -v ~/lahmacun_github/lahmacun/azuracast/liquidsoap_custom_delay_example.liq:/var/azuracast/liquidsoap_custom.liq -v ~/lahmacun_github/lahmacun/azuracast/test/icecast_test.xml:/var/azuracast/icecast_test.xml -v ~/lahmacun_github/stations\ media\ \(local\):/var/azuracast/stations/lahmacun_radio/ -p 127.0.0.1:8000:8000/tcp -p 127.0.0.1:8005:8005/tcp -it --user=azuracast --entrypoint /bin/bash liquidsoap-local:2.0.0`
  
1. **Run the test Icecast server** (included in the image) by `icecast -c icecast_test.xml -b` (`icecast_test.xml` can be found under `/azuracast/test`). Note that the `-b` option to run the Icecast server in the background. 

1. **Run Liquidsoap configuration** file by `liquidsoap /var/azuracast/liquidsoap_custom.liq`.   


