The Firebase module provides synchronization with a remote DB backend; this allows a presentation to be controlled remotely (slave), to remotely control others (master) or both at once.

Setting this up is pretty easy and straightforward. You will need to perform these steps:

* Get a [Firebase](https://www.firebase.com/) account. There is no need to register one; you can login with an existing GitHub account
* Configure the Firebase module:
```js
Slides.modules.firebase = {
	url: "https://youraccount.firebaseio.com/slides",
	write: true,
	auth: "github"
}
```
* The `write:true` option causes this presentation to act as a master, propagating local slide changes to the remote database.

### Security
1. If you want 