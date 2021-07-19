# Modal

A component that displays a modal, Using this modal component requires that you use it in conjunction with another component to call it. [ButtonModal](https://github.com/MSK998/markdown-blog/wiki/Component-ButtonModal) outlines a nice pre-packaged version wrapped into a button.

![](https://github.com/MSK998/markdown-blog/blob/master/wiki/images/ModalButton_ModalExample.png)

## Props

The modal takes 3 properties. This modal will display until dismissed by the user, by either confirming which will fire a confirm event, or cancelled which will fire a cancel event.

### `title`

Choose what the title of the modal will display.

- required: yes
- string

### `body`

Choose what the body of the modal will display.

- required: no
- string

### `warn`

If true then the affirmative action of the modal will be red. If false, it will default to the primary colour.

- required: no
- options: `true`, `false`

## Emits

### `confirm`

Will trigger when the affirmative action is selected. This can be used to let the parent component know to perform an action.

### `cancel`

Will trigger when the negative action is selected. This can be used to let the parent know to hide the modal as the user has cancelled the action.

## Example

In the parent component:

```
<template>
    <teleport to=".router" v-if="isOpen">
      <modal
        title="Delete Article"
        body="Are you sure you want to delete this article?"
        warn="true"
        @cancel="modalOpen"
        @confirm="confirm"
      />
    </teleport>
</template>

<script>
import Modal from "@/components/Modal.vue";

export default {

  data() {
    return {
      isOpen: false,
    };
  },
  methods: {
    modalOpen(){
      this.isOpen = !this.isOpen
    },
    confirm(){
      // Confirm logic
    }
  }
}
</script>
```