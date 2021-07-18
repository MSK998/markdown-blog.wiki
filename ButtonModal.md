# ButtonModal Component

The button modal component is a component to generate the a modal with a confirmation window, many areas of the modal can be changed. This component is really useful to warn the user of an action that has important consequences. 

## Props

The button takes 5 properties, 3 of which are passed into the base modal component. It will teleport the component to the .router class area, where the modal will display until dismissed by the user by either confirming the change or cancelling. 

### `title` 

Choose what text the button will display.

- required: yes
- string

### `buttonStyle`

Choose the styling of the button.

- required: no
- options: `primary`, `warn`, `none`

### `modalTitle`

The title of the modal.

- required: yes
- string

### `modalBody`

The body text of the modal

- required: no
- string

### `modalWarn`

Will style the affirmative action of the modal, i.e. the confirm button in the modal

- required: no
- options: `true`, `false`

## Emits

### `confirm`

This event will trigger when the affirmative action in the modal is selected, this then cascades into the button and then therefore the parent component that this component is in.

## Example

```
<button-modal
        title="Delete"
        buttonStyle="warn"
        modalTitle="Delete Article"
        modalBody="Are you sure you want to delete this article?"
        modalWarn="true"
        @confirm="deleteArticle"
      />
```

With the confirm even calling the deletion of an article:

```
methods: {
    deleteArticle() {
      this.$store.dispatch("articles/deleteArticle", this.article.id);
    },
  },
```

The outcome being: 

![](https://github.com/MSK998/markdown-blog/blob/master/wiki/images/ModalButton_Example.png)

![](https://github.com/MSK998/markdown-blog/blob/master/wiki/images/ModalButton_ModalExample.png)
