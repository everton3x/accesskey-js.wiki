**How to use the same shortcut key for different actions on the same web page?**

Imagine that you have a form with several fields linked to a modal for selecting the field value. Something like this:

![image](https://github.com/everton3x/accesskey-js/assets/582620/99056564-fcba-401e-beb1-8f48bb6e852f)

Note that on the form, both fields have the same shortcut key.

In this type of scenario, the expected behavior for the `F2` key (used in the example) is:

1. If pressed **outside the form**, nothing happens;
2. If pressed when the **focus is on the Search field**, the action linked to the Search field action button is executed;
3. If pressed when the **focus is on the User field**, the action linked to the User field action button is performed.

**So how do we implement this using Accesskey.js?**

In this situation, we need to use the `accesskey-context` attribute, defining each of the fields as a separate context.

```html
<div class="fields">

  <div class="field" accesskey-context id="search">
    <div class="ui labeled action input">
      <div class="ui label">Search:</div>
      <input type="text" placeholder="Press F2 to access..." accesskey="f2" accesskey-handler="showAlert">
      <button type="button" class="ui icon button" onclick="showAlert(event, document.querySelector('#search input'), document.getElementById('search'))">
        <i class="search icon"></i>
      </button>
    </div>
  </div>
  
  <div class="field" accesskey-context id="user">
    <div class="ui labeled action input">
      <div class="ui label">User:</div>
      <input type="text" placeholder="Press F2 to access..." accesskey="f2" accesskey-handler="showAlert">
      <button type="button" class="ui icon button" onclick="showAlert(event, document.querySelector('#user input'), document.getElementById('search'))">
        <i class="user icon"></i>
      </button>
    </div>
  </div>

</div>
```

We will also need to add a custom handler with the `accesskey-handler` attribute for each of the fields (and make it also fire when the action button is clicked).

---

Check out the complete code in the file attached to the page.

To see the example, run the following commands in the terminal, within the example directory:
[how-to-same-hotkey.zip](https://github.com/user-attachments/files/15932025/how-to-same-hotkey.zip)


```bash
npm install
npm run dev
```