## Code and Export
- Create a new tab with a clean sub class "SuperRomanesco" in Prescene Sketch
- Give a number ID to this one. This number must be in the series of the other. No interruption from the first item ID to the last ID.
- When your code is done, run the Prescene to create the index of your items in the folder `index_romanesco_objects.csv : Prescene-#/preferences/objects` paste this one in the to the folder `Controleur-#/preferences/objects`.
- Change or add a thumbnail for your object `Controleur_##/data/thumbnail/.../file`+`className`+`.png` there is 4 pic for each object. Size 22x22 pixel in png mode. You can use the illustrator file in the [MISC/design/picto](MISC/design/Picto) folder.
- Run the sketch Controleur
- If your code works fine, you can past your brick in the folder `Scene-##`

## Built Romanesco on OSX
- Before export your sketches
- Create a main folder, in this one create a folder named "sources".
- In "sources" you create "preferences" folder
- In "preferences" you drop :
 - "background_shader" folder
 - "Font" folder 
 - "network" folder 
 - "objects" folder 
 - "pixel" folder
 - sketchProperty.csv file
 - "setting" folder 
 - shaderBackgroundList.csv file 
 - sliderListEN.csv file
 - sliderListFR.csv file
- In "sources" you create "import" folder
 - In "import" folder, you drop your "font" folder and you can drop or add "bitmap", "karaoke", "movie" and "svg" folder. After you can use this folder to add your files.svg in "svg", files.mov in "movie", files.txt in "karaoke", files.png or files.jpg in "bitmap" folder.
- Becareful, if you change or add new sliders in the file "sliderListEN.csv" or "sliderListFR.csv" don't forget to copy in your folder application, because if you don't do that the controler make a crash and you don't know why :)

## Export app
In each sketch you have on the top of main tab different setting to export this one.

### Sketch: A__Romanesco_32
Nothing particular to do for exportation, just give a name you want for your launcher !

### Sketch A__control_32
Select which mode `DEV MOD` `DIRECT` or `LIVE` you want and disable the other 
```
// DEV MOD
boolean DEV_MODE = true; // inter alia, path preferences folder, curtain
boolean LIVE = false;
boolean MIROIR = false;
boolean KEEP_BUTTON_ITEM_STATE = true;


// DIRECT
/*
boolean LIVE = false;
boolean MIROIR = false;
boolean KEEP_BUTTON_ITEM_STATE = true;
boolean DEV_MODE = false;  // inter alia, path preferences folder, curtain
*/


// LIVE
/*
boolean LIVE = true;
boolean MIROIR = false;
boolean KEEP_BUTTON_ITEM_STATE = true;
boolean DEV_MODE = false; // inter alia, path preferences folder, curtain
*/
```


- Check your internet connexion and run.

## Built Romanesco on Linux
- Need help to do that.

## Built Romanesco on Windows
- Need help to do that.

## Libraries used for the application
- OSC, add from libraries Manager of Processing.
- [Geomerative](http://www.ricardmarxer.com/geomerative/)
- [Leapmotion](https://github.com/heuermh/leap-motion-processing)
- [Tablet](http://interfaze.info/libraries/tablet/)
- Syphon, add from libraries Manager of Processing.
- Video, add from libraries Manager of Processing.
- Minim, add from libraries Manager of Processing.
- The Midi Bus, add from libraries Manager of Processing.
- [Romefeeder, Toxilib](https://www.dropbox.com/s/jl0kr6tug7daut5/libraries_romanesco.zip?dl=0)
