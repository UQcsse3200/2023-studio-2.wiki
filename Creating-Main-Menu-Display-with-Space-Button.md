 
 #### Import statements required 
```
import com.badlogic.gdx.scenes.scene2d.ui.TextButton;
import com.badlogic.gdx.scenes.scene2d.utils.ChangeListener;
```
####The "Space" button is introduced as part of the main menu. When clicked, it triggers a specific event.
__```
TextButton SpaceBtn = new TextButton("Space", skin);__
SpaceBtn.addListener(__
    new ChangeListener() {__
        @Override__
        public void changed(ChangeEvent changeEvent, Actor actor) {__
            logger.debug("Space button clicked");__
            entity.getEvents().trigger("space");
        }
    });```

#####  Alignment and Staging

```table.add(SpaceBtn).padTop(15f);
                table.add(title);
ˇ stage.addActor(title);
                stage.addActor(table);```

