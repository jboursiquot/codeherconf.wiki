In this walkthrough, we'll use Ruby and a trimmed-down version of Rails called Rails-API to help us quickly assemble a very simple Note-taking API.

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

> Go into your `notes` directory. Using your favorite text editor, open the `Gemfile` file and add the following at the bottom: `gem 'active_model_serializers'`. This _gem_ will help us control the amount of information our API outputs later on. Run `bundle install` from your application's directory.

Once the application have been generated and all the gem dependencies have been downloaded and installed, list out the contents of the `notes` folder which should look something like this:

```bash
$ ls -l
total 40
-rw-r--r--   1 jboursiquot  101845262   464 Sep 11 22:36 Gemfile
-rw-r--r--   1 jboursiquot  101845262  2712 Sep 11 22:36 Gemfile.lock
-rw-r--r--   1 jboursiquot  101845262   478 Sep 11 22:34 README.rdoc
-rw-r--r--   1 jboursiquot  101845262   249 Sep 11 22:34 Rakefile
drwxr-xr-x   6 jboursiquot  101845262   204 Sep 11 22:34 app
drwxr-xr-x   7 jboursiquot  101845262   238 Sep 11 22:34 bin
drwxr-xr-x  11 jboursiquot  101845262   374 Sep 11 22:34 config
-rw-r--r--   1 jboursiquot  101845262   153 Sep 11 22:34 config.ru
drwxr-xr-x   4 jboursiquot  101845262   136 Sep 11 22:35 db
drwxr-xr-x   4 jboursiquot  101845262   136 Sep 11 22:34 lib
drwxr-xr-x   4 jboursiquot  101845262   136 Sep 11 22:35 log
drwxr-xr-x   7 jboursiquot  101845262   238 Sep 11 22:34 public
drwxr-xr-x   9 jboursiquot  101845262   306 Sep 11 22:34 test
drwxr-xr-x   6 jboursiquot  101845262   204 Sep 11 22:35 tmp
```

> If you're familiar with Rails or any modern server side MVC framework, you might notice the absence of the `app/views` folder. This is because an API application always returns raw data to its consumers. It is the job of the consumer to render the data in a meaningful way to the end user.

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
2. Run the server using `rails server` and navigate to `http://localhost:3000/notes`. You should see a `uninitialized constant NotesController` error. This is Rails telling us that although we've configured some routing, we're missing parts of the implementation.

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
      create    db/migrate/20140913153118_create_notes.rb
      create    app/models/note.rb
      invoke  api_resource_route
       route    resources :notes, except: [:new, :edit]
      create  app/serializers/note_serializer.rb
      invoke  scaffold_controller
      create    app/controllers/notes_controller.rb
      invoke    serializer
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

### Under the Hood

It's might be hard to believe but you've just built an API. Let's look at how the client-server communication in more details.

When you navigated to `http://localhost:3000/notes`, your *client* (the browser in this case), issued a `GET` request for the *resources* at `/notes`. Let's issue this request again, but this time, using the command line tool `curl` with a flag for verbose output.

```bash
$ curl -v http://localhost:3000/notes
* Adding handle: conn: 0x7f9123804000
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x7f9123804000) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 3000 (#0)
*   Trying ::1...
*   Trying 127.0.0.1...
* Connected to localhost (127.0.0.1) port 3000 (#0)
> GET /notes HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:3000
> Accept: */*
>
< HTTP/1.1 200 OK
< X-Frame-Options: SAMEORIGIN
< X-Xss-Protection: 1; mode=block
< X-Content-Type-Options: nosniff
< Content-Type: application/json; charset=utf-8
< Etag: "d751713988987e9331980363e24189ce"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: 68e8891d-6adf-4dd7-85d7-db888b94bf69
< X-Runtime: 0.001713
* Server WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08) is not blacklisted
< Server: WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08)
< Date: Sat, 13 Sep 2014 14:36:38 GMT
< Content-Length: 2
< Connection: Keep-Alive
<
* Connection #0 to host localhost left intact
[]
```

Look at the part with the ">" we see:

```bash
> GET /notes HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:3000
> Accept: */*
```

Let's break this down:

* `> GET /notes HTTP/1.1`: HTTP verb, path, HTTP protocol version
* `> User-Agent: curl/7.30.0`: How the *client* identifies itself to the server. `cURL` is the command line client we used to make the request. When you use a browser like Chrome, Safari or Firefox, they will each identify themselves as those user agents.
* `> Host: localhost:3000`: This is the address of the server we're sending the request to. In this case, `localhost` means our own computer and the `:3000` part is the port our API is running under.
* `> Accept: */*`: Tells the server that we will accept a `response` of any type. More on that later.

In our output, the server's response is delineated with "<" symbols:

```bash
< HTTP/1.1 200 OK
< X-Frame-Options: SAMEORIGIN
< X-Xss-Protection: 1; mode=block
< X-Content-Type-Options: nosniff
< Content-Type: application/json; charset=utf-8
< Etag: "d751713988987e9331980363e24189ce"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: 68e8891d-6adf-4dd7-85d7-db888b94bf69
< X-Runtime: 0.001713
* Server WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08) is not blacklisted
< Server: WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08)
< Date: Sat, 13 Sep 2014 14:36:38 GMT
< Content-Length: 2
< Connection: Keep-Alive
<
```

Let's focus on the interesting bits:

* `< HTTP/1.1 200 OK`: Indicates that the server successfully processed our request and returns an `HTTP Status Code 200`
* `< Content-Type: application/json; charset=utf-8`: The type of content the server has decided to return to us `application/json`. 

And finally, `the response body`:

```json
[]
```

### Using our API

We'll continue using `curl` on the command line to interact with our API but at this point you could potentially create a graphical interface using web technology (HTML/CSS/JS), mobile SDKs (iOS, Android, Windows Mobile, etc) or anything that can talk `HTTP`.

Before we do however, we need to make some changes to our `NotesController` for it to allow the submission of certain fields we want to process. Open up `app/controllers/notes_controller.rb` in your favorite editor and update the following methods:

From:

```ruby
  def create
    @note = Note.new(params)
    ...
  end
```

To:

```ruby
  def create
    @note = Note.new(note_params)
    ...
  end
```

From:

```ruby
  def update
    @note = Note.find(params[:id])
    if @note.update(params[:note])
      head :no_content
    else
      render json: @note.errors, status: :unprocessable_entity
    end
  end
```

To: 

```ruby
  def update
    @note = Note.find(params[:id])

    if @note.update(note_params)
      head :no_content
    else
      render json: @note.errors, status: :unprocessable_entity
    end
  end
```

Lastly, add the following keyword and method to the `NoteController` class:

```ruby
  private

  def note_params
    params.require(:note).permit(:title, :age)
  end
```

Run the server:

```bash
$ rails server
```

Now we're ready to make use of our API.

#### Creating a note

```bash
$ curl -i -X POST -d "note[title]=Bing is cool but...&note[body]=I still prefer Google" localhost:3000/notes

HTTP/1.1 201 Created
X-Frame-Options: SAMEORIGIN
X-Xss-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Location: http://localhost:3000/notes/13
Content-Type: application/json; charset=utf-8
Etag: "35e2a6f5d03be773d187f4238a753e99"
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: dea35b3f-f38d-4ab1-b38a-76580023cb9c
X-Runtime: 0.004255
Server: WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08)
Date: Sat, 13 Sep 2014 17:31:16 GMT
Content-Length: 150
Connection: Keep-Alive

{"id":13,"title":"Bing is cool but...","body":"I still prefer Google","created_at":"2014-09-13T17:31:16.893Z","updated_at":"2014-09-13T17:31:16.893Z"}
```

Note the response status code of `201 Created` and the JSON response body.

#### Create another note

```bash
$ curl -i -X POST -d "note[title]=Code(Her) Conference Rocks&note[body]=OMG\! So much fun\!" localhost:3000/notes

HTTP/1.1 201 Created
X-Frame-Options: SAMEORIGIN
X-Xss-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Location: http://localhost:3000/notes/14
Content-Type: application/json; charset=utf-8
Etag: "4175f9fc97acbdb23f4509b43729ee7f"
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: b533e81f-9246-4ba9-b792-625a317e0538
X-Runtime: 0.003734
Server: WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08)
Date: Sat, 13 Sep 2014 17:32:13 GMT
Content-Length: 153
Connection: Keep-Alive

{"id":14,"title":"Code(Her) Conference Rocks","body":"OMG! So much fun!","created_at":"2014-09-13T17:32:13.598Z","updated_at":"2014-09-13T17:32:13.598Z"}
```

#### Retrieve list of notes

```bash
$ curl -i -X GET localhost:3000/notes

HTTP/1.1 200 OK
X-Frame-Options: SAMEORIGIN
X-Xss-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Content-Type: application/json; charset=utf-8
Etag: "1afbf65943ecdd9dd42435039282dcf3"
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: ca2fb039-ebf5-4c96-8783-7270ba7a22cd
X-Runtime: 0.002164
Server: WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08)
Date: Sat, 13 Sep 2014 17:34:54 GMT
Content-Length: 306
Connection: Keep-Alive

[{"id":13,"title":"Bing is cool but...","body":"I still prefer Google","created_at":"2014-09-13T17:31:16.893Z","updated_at":"2014-09-13T17:31:16.893Z"},{"id":14,"title":"Code(Her) Conference Rocks","body":"OMG! So much fun!","created_at":"2014-09-13T17:32:13.598Z","updated_at":"2014-09-13T17:32:13.598Z"}]%
```

#### Update an existing note

```bash
$ curl -i -X PATCH -d "note[title]=Google is cool but...&note[body]=I now use Bing" localhost:3000/notes/13
HTTP/1.1 204 No Content
X-Frame-Options: SAMEORIGIN
X-Xss-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Cache-Control: no-cache
X-Request-Id: 2c009766-4a76-4b96-bd6a-206abd6c0419
X-Runtime: 0.015942
Server: WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08)
Date: Sat, 13 Sep 2014 17:41:15 GMT
Connection: Keep-Alive
```

Note that there was no response body and that the response status was `204 No Content`.

#### Delete an existing note

```bash
$curl -i -X DELETE localhost:3000/notes/13

HTTP/1.1 204 No Content
X-Frame-Options: SAMEORIGIN
X-Xss-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Cache-Control: no-cache
X-Request-Id: 17512601-fc3d-4bee-b060-35e85e09b7e2
X-Runtime: 0.003661
Server: WEBrick/1.3.1 (Ruby/2.1.2/2014-05-08)
Date: Sat, 13 Sep 2014 17:45:29 GMT
Connection: Keep-Alive
```

Note the response code of `204 No Content`. If you were to get a listing of your notes as you did above, you'd find that the response no longer includes note with ID 13:

```bash
$ curl -X GET localhost:3000/notes

[{"id":14,"title":"Code(Her) Conference Rocks","body":"OMG! So much fun!","created_at":"2014-09-13T17:32:13.598Z","updated_at":"2014-09-13T17:32:13.598Z"}]%
```

## Where to go from here

* If you like the Ruby Programming Language and want to learn more, check out http://ruby-lang.org
* If you like the Rails framework and you're interested in learning more about it, check out http://rubyonrails.org
* If you're already familiar with Rails and want to use it purely to build APIs, check out a free video here http://railscasts.com/episodes/348-the-rails-api-gem. 