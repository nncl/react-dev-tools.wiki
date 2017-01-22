Welcome to the react-dev-tools wiki!

Please, follow [this link](https://facebook.github.io/react/blog/2014/01/02/react-chrome-developer-tools.html) for more information.

## Installing

- Enable Incognito mode and Access to URL files as well on Chrome settings
- Then access a react website, open inspect and enjoy it into React tab 👍 

## Tips

- More you think about components, better 👍 
- More you break up things, more they can be reusable
- Before connect the data, just add static information - make it look just as pretty as you want to it be
- Picture the data coming from the top down, go to component to component to component, you know?! Design your app like this, as react way
- Get the UI of your component done, not the hole app like static state, break it into more components with static data, and then...

## Important notes about React

Such as architeture, Autobinding & `this`...

### Auto Binding

React makes `this` on its own component, thats why you should not care about it when add this property into your code.

### Separation of Concerns

- Composability (ão)

When creating components you are automatically separating concerns, which is awesome. So build different concerns into different components.

### Virtual DOM

React is fat because it never talks directly with the real DOM. But you can still use DOM API as well to talk w/ DOM.

### WHAT SHOULD NOT GO IN STATE

- Computed data
- React components: build them in `render()` 
- Duplicated data from props: let's say you have to save the initial value of props, than you can save it into a state.

### Events & Supported Events

[Click here bro](https://facebook.github.io/react/docs/events.html)

#### SyntheticEvent

If you need to work with real DOM, use this event, although I've never needed it 👍 

### Notes

- NEVER update `this.state` directly
