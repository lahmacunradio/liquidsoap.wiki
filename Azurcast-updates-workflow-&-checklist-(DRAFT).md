- [ ] Check Azuracast commits/releases: what features do we expect? 

Complete following checklist on **dev server**. 

- [ ] Azuracast checks
    - [ ] Upload media
    - [ ] Edit media data (add art work, change title)
    - [ ] Change playlist (e.g., add newly loaded media to off air)
    - [ ] Add/rename playlist
- [ ] Liquidsoap (LS) checks
    - [ ] No errors/warning in LS logs
        - [ ] Check if all playlists load their respective track(s)
    - [ ] Radio starts and plays 
    - [ ] Try if jingle is played between two off air tracks 
    - [ ] Try live source 
        - [ ] if it connects
        - [ ] if the current music fades out before switching to live source
        - [ ] if the front end looks ok
        - [ ] if the the music fades back after disconnecting the live source
    - [ ] Try scheduled show (hint: play with time in LS config)
        - [ ] if it gets started
        - [ ] if fading out off air music before works
        - [ ] if fading in off air music after works