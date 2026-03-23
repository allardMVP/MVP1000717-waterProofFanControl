# This the default template.

## You should replace this with something useful

If you see all this text this repo is not fully setup.....



This repo is setup to automatically build and release the correct KiCAD outputs for fabrication and assembly.

The majority of the leg work has been done to make this work.  There is only one thing you will need to do for this to work:

In github go to your [profile settings](https://github.com/settings/tokens).

Generate a new token.  COPY IT TO SOME PLACE ON YOUR COMPUTER OR WHERE YOU SAVE PASSWORDS!!!  It will only be displayed once and you do not want to have to add a new token everytime you create a new PCB.

Create the github repo for this repository.  Go to the settings area under secrets, actions.  Click the "New repository secret" button and paste the token created above in the value area.  Name it `ACCESSKICAD`.  Done.  Now everytime you add a tag to the repo and push it github will build all the fabrication files and create a release from it.
