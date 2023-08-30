##### The "Space" button is introduced as part of the main menu. When clicked, it triggers a specific event.
 
`TextButton SpaceBtn = new TextButton("Space", skin);
SpaceBtn.addListener(
    new ChangeListener() {
        @Override
        public void changed(ChangeEvent changeEvent, Actor actor) {
            logger.debug("Space button clicked");
            entity.getEvents().trigger("space");
        }
    });`

#####  Alignment and Staging
`table.add(SpaceBtn).padTop(15f);
                table.add(title);
ˇ stage.addActor(title);
                stage.addActor(table);`

