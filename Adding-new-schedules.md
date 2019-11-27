**Liquidsoap**

1. Create new advanced playlist (in Azuracast webadmin). 
    * Create new playlist. Set scheduling option to `Advanced playlist` in its `Scheduling` tab.
    * Note that all other settings (except the name are ignored for advanced playlists).   
2. Add first show to new playlist
    * Upload first show. **Note**: this is needed otherwise Azuracast won't initiate the playlist properly (probably because it would think it's useless) and Liquidsoap will have a problem with it. In need possible but disliked workaround is adding existing media as fake. 
3. Create new branch for show config changes. There are three things to update in [liquidsoap_custom.liq](https://github.com/mmmnmnm/lahmacun/blob/master/azuracast/liquidsoap_custom.liq) file: 
    *  Add the new playlist by copying an existing one e.g. [this](https://github.com/mmmnmnm/lahmacun/blob/db4916824f8e861fe78b34ae0a20bbae52716280/azuracast/liquidsoap_custom.liq#L165-L167) and replacing the new playlist's name. **Note**: the playlist name (e.g., Midnight Song) will be rewritten by Azuracast (e.g., midnight_song), accents are ommitted. 
    * Add a new transition line by copying an existing one e.g. [this](https://github.com/mmmnmnm/lahmacun/blob/db4916824f8e861fe78b34ae0a20bbae52716280/azuracast/liquidsoap_custom.liq#L306). 
    * Add the time schedule based on the existing ones e.g. [this](https://github.com/mmmnmnm/lahmacun/blob/db4916824f8e861fe78b34ae0a20bbae52716280/azuracast/liquidsoap_custom.liq#L339). **Note**: currently (winter time) we're one ahead of the server time (UTC+1).  
4. Open pull request 
    * This way front & back-end can be verified, staged, & published in sync. 
5. Log into the Azurcast server reset then pull the latest commit. 
    * **Note**: you will have to reset git (`git reset --hard` or `git checkout -- <filepath>`) because the `liquidsoap_custom.liq` file has been locally changed upon the last schedule update. (see step #6)
6. Go to `./lahmacun/azuracast/` and search & replace the `AZURA_KEY` and `ICECAST_KEY` in the new `liquidsoap_custom.liq` file.
    * The keys are in a text file in the root folder. 
7. Do `docker-compose down` and `docker-compose up -d`.
    * **Note**: this is necessary otherwise the new file won't be mounted properly. Also note that docker-compose restart won't do it. THIS STEP WILL RESTART THE ENTIRE RADIO BACKHAND SERVER AND THE CURRENT SONG WILL BE INTERRUPTED. NEVER DO IT DURING SCHEDULED SHOWS. THE BEST IS TO DO IT AT OFF TIMES AFTER CHECKING THAT NOBODY IS LISTENING. 
8. Check the Azuracast log that there has been no error upon startup and that the new schedule has been loaded with 1 track (in webadmin).  
9. Document actions in our shared table for new future shows (aka Új műsorok beforgatása).      
 
**Front-end checks**:
  * the show has a sub-page; 
  * the show is in the shows menu;
  * the show is on our time table and that the time slot is correct.   
  * **Note**: this is usually done by the front-end team.   