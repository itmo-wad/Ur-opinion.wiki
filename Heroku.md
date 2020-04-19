Heroku is automatically connected to this repository on the branch "heroku" on Github.

So any change on this branch will automatically  deploy on this site: 
[ur-opinion on heroku](https://ur-opinion.herokuapp.com/)

But in case of any problems in automatically  deploying (because of limiting features for the account)

Here are instructions  to commit and push manually :

`$heroku login`

`$cd ur-opinion/`

`$ git init`

`$ heroku git:remote -a ur-opinion`

`$ git add .`

`$ git commit -am "make it better"`

`$ git push heroku master` 
