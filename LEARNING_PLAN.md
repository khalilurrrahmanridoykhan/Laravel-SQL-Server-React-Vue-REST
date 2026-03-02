# Full-Stack Learning Plan: Laravel + SQL Server + React/Vue + REST

This guide turns the topics into a single, practical project so you learn by building.

## Goal Project
**Mini Blog + Admin Dashboard**
- Users can register/login
- Users can create posts
- Admin sees basic stats
- REST API endpoints for posts
- Simple React or Vue UI consumes the API

---

## Phase 1 — Laravel Basics (1–2 weeks)
**Goal**
- Build full CRUD for posts with Blade views and validation
- Use Eloquent relationships between users and posts
- Seed realistic data for testing

**Focus**
- Routing & Controllers (`Route::get()`, `Route::post()`, RESTful controllers)
- Models & Eloquent ORM (relations: `hasOne`, `hasMany`, `belongsTo`)
- Querying (`where`, `with`, `pluck`)
- Blade Templates (loops, conditionals, includes, layouts)
- Validation (`$request->validate([...])`)
- Migrations & Seeders
- Middleware (auth, authorization)

**Build Tasks**
- Create `User` and `Post` models + migrations
- Define relationship: `User hasMany Posts`
- CRUD for posts
- Blade pages for list/create/edit
- Validate form data
- Seed fake users and posts

**Step-by-Step (Start Here)**
1. Create or open your Laravel app.
   If you already have a project, skip to Step 2.
   ```bash
   composer create-project laravel/laravel mini-blog
   cd mini-blog
   php artisan key:generate
   ```
2. Configure database in `.env` and run the default migrations.
   ```bash
   php artisan migrate
   ```
3. Create the `Post` model + migration.
   ```bash
   php artisan make:model Post -m
   ```
4. Define the posts table schema in the migration.
   ```php
   // database/migrations/xxxx_xx_xx_create_posts_table.php
   Schema::create('posts', function (Blueprint $table) {
       $table->id();
       $table->foreignId('user_id')->constrained()->onDelete('cascade');
       $table->string('title');
       $table->text('body');
       $table->timestamps();
   });
   ```
5. Define Eloquent relationships.
   ```php
   // app/Models/User.php
   public function posts()
   {
       return $this->hasMany(Post::class);
   }

   // app/Models/Post.php
   public function user()
   {
       return $this->belongsTo(User::class);
   }
   ```
6. Create a resource controller for posts.
   ```bash
   php artisan make:controller PostController --resource
   ```
7. Add routes for the resource controller.
   ```php
   // routes/web.php
   use App\Http\Controllers\PostController;

   Route::resource('posts', PostController::class);
   ```
8. Implement basic CRUD in `PostController`.
   Focus on `index`, `create`, `store`, `edit`, `update`, `destroy`.
   ```php
   // app/Http/Controllers/PostController.php
   public function index()
   {
       $posts = Post::with('user')->latest()->get();
       return view('posts.index', compact('posts'));
   }

   public function store(Request $request)
   {
       $data = $request->validate([
           'title' => 'required|string|max:255',
           'body' => 'required|string',
       ]);

       $request->user()->posts()->create($data);
       return redirect()->route('posts.index');
   }
   ```
9. Create Blade views and a layout.
   - `resources/views/layouts/app.blade.php`
   - `resources/views/posts/index.blade.php`
   - `resources/views/posts/create.blade.php`
   - `resources/views/posts/edit.blade.php`

   Example loop with conditionals:
   ```php
   @if ($posts->count())
       @foreach ($posts as $post)
           <h2>{{ $post->title }}</h2>
           <p>{{ $post->body }}</p>
       @endforeach
   @else
       <p>No posts yet.</p>
   @endif
   ```
10. Add validation errors display in forms.
    ```php
    @if ($errors->any())
        <ul>
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    @endif
    ```
11. Create seeders for test data.
    ```bash
    php artisan make:seeder PostSeeder
    ```
    ```php
    // database/seeders/PostSeeder.php
    public function run()
    {
        User::factory()
            ->count(5)
            ->hasPosts(3)
            ->create();
    }
    ```
12. Protect routes using middleware.
    ```php
    // routes/web.php
    Route::middleware('auth')->group(function () {
        Route::resource('posts', PostController::class)->except(['index', 'show']);
    });
    ```

**Phase 1 Checkpoint**
- You can create, edit, delete posts
- Posts belong to users
- Views render lists and forms
- Validation errors appear in the UI
- Seeded data appears after `php artisan db:seed`

---

## Phase 2 — SQL Server Fundamentals (1 week)
**Focus**
- CRUD: `SELECT`, `INSERT`, `UPDATE`, `DELETE`
- Joins: `INNER`, `LEFT`, `RIGHT`
- Aggregation: `COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`
- Stored procedures & triggers
- Indexes (clustered vs non-clustered)

**Practice Queries**
- Total posts per user (group by + count)
- Users with zero posts (left join + null check)
- Stored procedure: insert employee + return ID

---

## Phase 3 — REST API + Authentication (1 week)
**Focus**
- HTTP methods: `GET`, `POST`, `PUT/PATCH`, `DELETE`
- Status codes: `200`, `201`, `400`, `404`
- JSON request/response
- Token auth (JWT or Sanctum)

**Build Tasks**
- API route: get posts for a user
- API route: create post
- Protect routes with auth
- Return JSON with `response()->json([...])`

---

## Phase 4 — React or Vue (1–2 weeks)
**React Key Points**
- Components, props, state (`useState`)
- Lifecycle (`useEffect`)
- Events (`onClick`, `onChange`)
- Lists (`map`) + conditionals

**Vue Key Points**
- Directives: `v-bind`, `v-model`, `v-for`, `v-if`
- Methods, computed, watchers
- Props and `@emit`

**Build Tasks**
- Fetch posts from API
- List posts with search filter
- Add form to create post

---

## Daily Practice Questions
Pick 1–2 per day and solve in your project.

**Laravel**
- Write a route to fetch users registered in last 30 days
- Validate name, email, and age > 18
- Define `User hasMany Posts`

**SQL Server**
- Total sales per customer in last year
- Users who didn’t place any orders
- Stored procedure to insert employee + return ID

**Frontend**
- React counter on button click
- Vue input bound with `v-model`
- User list with search filter

**REST**
- API endpoint to fetch posts for a user
- POST endpoint returning success JSON
- Explain JWT usage for protected routes

---

## Minimal Artisan Commands
- `php artisan make:model Post -m`
- `php artisan make:controller PostController --resource`
- `php artisan migrate`
- `php artisan db:seed`
- `php artisan tinker`

---

## Suggested Weekly Routine
- Mon–Thu: Build + learn (1–2 hrs/day)
- Fri: SQL practice on your project data
- Sat: Refactor + improve
- Sun: Review + answer practice questions

---

If you want, I can expand this into a day-by-day plan or add code examples for each task.
