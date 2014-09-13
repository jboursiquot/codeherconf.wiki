In this walkthrough, we'll use Ruby and a trimmed-down version of Rails called Rails-API to help us quickly assemble a Note-taking API.

### What are we building?

Before we jump in, we need to think about what type of functionality our API will support. After going through some iterations, we expect our API support the following use cases:

1. As an API consumer, I want to create a new `Note`, passing in a `title` and a `body` as parameters.
2. As an API consumer, I want to update an existing `Note`, passing in part or all attributes that I would like updated.
3. As an API consumer, I want to delete an existing `Note` by passing in its ID.
4. As an API consumer, I want a listing of all `Note` objects.

Requirements in hand, let's get started.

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

### Start with Routes

> Understanding of REST & HTTP Verbs assumed beyond this point

Rails follows a RESTful approach to routing (http://guides.rubyonrails.org/routing.html). For our API to support the requirements we outlined above, we'll define a resource called `notes` in our `config/routes.rb` file.

Open up `config/routes.rb` in your favorite text editor and add the following anywhere after line 1: `resources :notes`. Save.

On the command line, we'll ask the framework to list out the "routes" we've defined in our API:

```bash
$ rake routes

   Prefix Verb   URI Pattern               Controller#Action
    notes GET    /notes(.:format)          notes#index
          POST   /notes(.:format)          notes#create
 new_note GET    /notes/new(.:format)      notes#new
edit_note GET    /notes/:id/edit(.:format) notes#edit
     note GET    /notes/:id(.:format)      notes#show
          PATCH  /notes/:id(.:format)      notes#update
          PUT    /notes/:id(.:format)      notes#update
          DELETE /notes/:id(.:format)      notes#destroy
```

While we're moving in the right direction with our API, there are a number of things that are not quite right here:

1. If you're familiar with Rails, you'll notice that the routes for showing a form for creating and editing of notes is listed (i.e. `GET /notes/new` and `GET /notes/:id/edit`). It is the job of the consumer to handle user interfaces.
2. Run the server using `rails server` and navigate to `http://localhost:3000/notes`. You should see a `uninitialized constant NotesController` error. This is rails telling us that although we've configured some routing, we're missing parts of the implementation.

Let's take a step back.

### Iterating quickly by scaffolding

Rails and by extension Rails-API come with the ability to generate a lot of boilerplate code for us. We will make use of the code-generator to scaffold our Notes API.

Return to your `config/routes.rb` and remove the `resources :notes` line you added previously. No worries, it'll be added again for you.

On the command line:

```bash
$ rails-api generate scaffold notes
```

You should see something like the following:

```bash
      invoke  active_record
      create    db/migrate/20140913120220_create_notes.rb
      create    app/models/note.rb
      invoke    test_unit
      create      test/models/note_test.rb
      create      test/fixtures/notes.yml
      invoke  api_resource_route
       route    resources :notes, except: [:new, :edit]
      invoke  scaffold_controller
      create    app/controllers/notes_controller.rb
      invoke    test_unit
      create      test/controllers/notes_controller_test.rb
```

Now running `rake routes` again, we'll see the following:

```bash
$ rake routes
Prefix Verb   URI Pattern          Controller#Action
 notes GET    /notes(.:format)     notes#index
       POST   /notes(.:format)     notes#create
  note GET    /notes/:id(.:format) notes#show
       PATCH  /notes/:id(.:format) notes#update
       PUT    /notes/:id(.:format) notes#update
       DELETE /notes/:id(.:format) notes#destroy
```

The scaffolding process created some SQL to generate some tables in our database for us. Before we proceed, we must tell Rails to actually run those SQL commands against the database to create the tables:

```bash
$ rake db:migrate

== 20140913120220 CreateNotes: migrating ======================================
-- create_table(:notes)
   -> 0.0010s
== 20140913120220 CreateNotes: migrated (0.0011s) =============================
```

Run our server: `$ rails server` and navigate to `http://localhost:3000/notes` again. Your output will look like this:

```json
[]
```