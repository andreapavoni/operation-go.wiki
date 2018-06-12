Welcome to the operation-go wiki!

if you have trouble with github signin change the following function in `statics/js/app.js`
```
// Use Oauth.io to login to GitHub
function githubLogin() {
      alias = "test"
      avatar = "test"
      email = "test@test.test"
      // set the cookie
      document.cookie="user=" + alias + "|" + avatar + "|" + email + ";path='/'";
      // show the opening scene
      openingScene();
  /* original code
  var provider = 'github';

  OAuth.popup(provider)
  .done(function(result) {
    result.me()
    .done(function (response) {
      // capture the global vars
      alias = response.alias;
      avatar = response.avatar;
      email = response.email;
      // set the cookie
      document.cookie="user=" + alias + "|" + avatar + "|" + email + ";path='/'";
      // show the opening scene
      openingScene();
    })
    .fail(function (err) {
      //alert("Error logging in to GitHub: " + err)
    });
  })
  .fail(function (err) {
    //alert("Error connecting to OAuth.io: " + err)
  });
  */
}
```