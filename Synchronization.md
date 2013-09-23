The Firebase module provides synchronization with a remote DB backend; this allows a presentation to be controlled remotely (slave), to remotely control others (master) or both at once.

Setting this up is pretty easy and straightforward. You will need to perform these steps:

* Get a [Firebase](https://www.firebase.com/) account. There is no need to register one; you can login with an existing GitHub account
* Configure the Firebase module:
```js
Slides.modules.firebase = {
	url: "https://youraccount.firebaseio.com/slides",
	write: true
}
```
* The `write: true` option causes this presentation to act as a master, propagating local slide changes to the remote database. If you want a presentation to act as a slave, specify `write: false` instead.

### Security
You will probably want to restrict the database access so only certain users are allowed to modify it (you do not want any fellow hackers to control your presentation, right?). To make this happen:

1. Modify the [security rules](https://www.firebase.com/docs/security/security-rules.html) of your Firebase as follows:
```js
{
  "rules": {
    ".read": true,
    "slides": {
      ".write": "auth.username == 'youruser'"
    }
  }
}
```
1. Specify the desired authentication method in the Firebase module config:
```js
Slides.modules.firebase.auth = "github";
```

For a list of available authentication methods, please check the [Firebase documentation](https://www.firebase.com/docs/security/simple-login-overview.html).