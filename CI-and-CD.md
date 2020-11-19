Orignally the project was using [Travis-CI](https://travis-ci.org/) for continuous integration but, due to consistantly long build times, switched to [Github Actions](https://github.com/features/actions). The inital set-up for Github Actions was time consuming due to outdated or incorrect documentation, but details on how Subscrypt was integrated with GA is detailed [here](https://catzkorn.dev/blog/postgres-github-actions/).

Deployment

Heroku was used for deployment. Details guides are provided such as[Getting Started on Heroku with Go](https://devcenter.heroku.com/articles/getting-started-with-go), [Heroku Buildpack for Go](https://elements.heroku.com/buildpacks/heroku/heroku-buildpack-go) and [Environmental Variables](https://devcenter.heroku.com/articles/config-vars).

Additionally, two additions were required in the file structure:
```Go
# go.mod: line 1
// +heroku goVersion go1.15
```

```Go
# Profile
web: ./bin/subscrypt
```