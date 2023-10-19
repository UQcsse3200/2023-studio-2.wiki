# Modified TitleBox Class

## Table of Contents

1. [Introduction](#introduction)
2. [Description](#description)
3. [Dependencies](#dependencies)
4. [Usage](#usage)
5. [Methods](#methods)
6. [Class Code](#class-code)
7. [Contributors](#contributors)

## Introduction

The `TitleBox` class is a custom dialog box in a game developed using LibGDX. It is designed to display a title, description, and an "OK" button for providing information to the player in a visually appealing and user-friendly manner.

## Description

### Class Structure

The `TitleBox` class extends the LibGDX `Dialog` class and provides the following features:

- Display a title at the top of the dialog.
- Display a description in a scrolling pane.
- Provide an "OK" button for interaction.

### Features

- Integration of enhanced visual elements and improved usability within the title box.
- Adding letter-by-letter text animations.
- Installation of TypingLabel library capabilities to TitleBox and DialogueBox classes.

### In Game Usage
- Asset being used
<img width="797" alt="dialogue1" src="https://github.com/UQcsse3200/2023-studio-2/assets/101425469/fff758a7-c02a-44d7-b719-18ed5f46a15a">

- Implementation
<img width="797" alt="dialogue1-implementation" src="https://github.com/UQcsse3200/2023-studio-2/assets/101425469/c2ba84ac-3f3d-46b3-9654-0a78bdf27ccc">


## Dependencies

The `TitleBox` class may have dependencies on external libraries or resources. Currently, there are no explicit dependencies mentioned in the provided code snippet.

## Usage

To use the `TitleBox` class in your LibGDX game, follow these steps:

1. Create an instance of the `TitleBox` class by providing the necessary parameters, such as the game instance, title, description, skin, and window style name.
2. Add any event listeners to respond to user interactions with the "OK" button.
3. Call the `showDialog(Stage stage)` method to display the dialog on the specified stage.


## Methods

 `TitleBox(GdxGame game, String[] title, String[] description, Skin skin, String[] windowStyleName)`

- Constructor for creating a `TitleBox` instance.

 `showDialog(Stage stage)`

- Method to display the dialog on the specified stage.

## Class Code

```java
 public TitleBox(GdxGame game, String[] title, String[] description, Skin skin, String[] windowStyleName) {
        super("", skin, windowStyleName[0]);
        this.game = game;
        setMovable(false);
        setResizable(true);
        setSize(Gdx.graphics.getWidth(), 350);
        setPosition(0, 0);


        Label titleLabel = getTitleLabel();
        titleLabel.setText(title[0]);
        titleLabel.setAlignment(Align.center);
        titleLabel.setFontScale(0.2f);
        titleLabel.setColor(Color.BLACK);

        descriptionLabel = new TypingLabel("", skin);


        // Initialize TypingLabel with your description
        descriptionLabel = new TypingLabel(description[0], skin);
        descriptionLabel.setAlignment(Align.center);
        descriptionLabel.setWrap(true);
        descriptionLabel.setColor(Color.BLACK);

        TextButton okButton = new TextButton("OK", skin);
        button(okButton, true);

        Entity entity = new Entity();
        okButton.addListener(
                new ChangeListener() {
                    @Override
                    public void changed(ChangeEvent changeEvent, Actor actor) {
                        String[] nextMessages = description;
                        String[] nextTitles = title;


                        nextIndex++;
                        if (nextIndex < nextTitles.length) {
                            getTitleLabel().setText(nextTitles[nextIndex]);
                            descriptionLabel.setText(nextMessages[nextIndex]);
                            setStyle(skin.get(windowStyleName[nextIndex], Window.WindowStyle.class));
                        } else {
                            remove();
                        }

                        entity.getEvents().trigger("ok");
                    }
                }

        );

        Table buttonTable = new Table();
        buttonTable.add(okButton).pad(20f).expandX().center().row();

        ScrollPane scrollPane = new ScrollPane(descriptionLabel, skin);
        scrollPane.setFadeScrollBars(false);
        scrollPane.setScrollingDisabled(true, false);
        getContentTable().add(scrollPane).width(Gdx.graphics.getWidth() * 0.8f).height(90f).right().padTop(50f).row();
        getContentTable().add(buttonTable).expandX().center();


    }
```

The full code implementation can be found in `TitleBox.java`.

## UML Diagram

<img width="475" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/86a70ea0-7d8d-40a9-96b6-6ea424e172a9">


## Contributors

- Yash Mittal (@YashMitttal} (s4823869)
- Dev Gupta (@DRG31) (xdrgx)

