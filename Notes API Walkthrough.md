In this walkthrough, we'll use Ruby and a trimmed-down version of Rails called Rails-API to help us quickly assemble a Note-taking API.

### Create a new app

```bash
$ rails-api new notes
```

Once the application have been generated and the gem dependencies have been downloaded and installed, go into your `notes` directory and list out the contents of the `app` folder.

```bash
$ cd notes/app
$ ls
```

You'll notice the following four directories: `assets`, `controllers`, `mailers`, `models`. If you're familiar with Rails or any modern server side MVC framework, you might notice the absence of a `views` folder. This is because an API application always returns raw data to its consumers. It is the job of the consumer to render the data in a meaningful way to the end user.
