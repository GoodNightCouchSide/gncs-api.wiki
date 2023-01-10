# How Adonis handles column names and associations
last week I learned something about how Adonis handles column names and associations. on earlier PRs that had mixed use of `snake_case` and `camelCase` on model fields, I thought the model class fields had to match the database column names. I didn’t realise Adonis actually expects you to use `snake_case` in the database, but `camelCase` in the model class, and it converts between them, and the fields it generates like `createdAt` are `camelCase` by default
normally it doesn’t matter which one you pick; if you declare a `@column()` in your model class as created_at or createdAt, both of these will map onto `created_at` in the database, however, for associations like `@belongsTo` or `@hasMany`, Adonis expects the foreign key to be declared in the model as `camelCase`. e.g. if you have a roles table with a `user_id` foreign key, the Role model needs to do this:
```
@column()
public userId: number // or whatever your ID type is

@belongsTo(() => User)
public user: BelongsTo<typeof User>
```
if you instead name the model field `user_id`, the association doesn’t work unless you tell it you’re using a non-standard foreign key name
so I’d recommend continuing to use `snake_case` in the database, but `camelCase` for model fields.


# How Adonis handles csrf tokens
The docs say you can pass a CSRF token in the `X-XSRF-TOKEN` header, but I have not got this to work. it does work if you pass the token in the `_csrf` field in a form or `fetch()` request, whether you’re using form or JSON encoding for the body.

Adonis has a `csrfMeta()` view function that generates a tag like `<meta name='csrf-token' content='CQLqfCXJ-Bl6uo9y6JgdcIbPaBpq2f5VtWpE'>`, so the client-side JS can fetch the token from this element

# Route protection
A tip based on some things I’ve had to do to get the full-stack stuff working: rather than hard-coding page URLs in the code, use named routes, i.e. `<a href="{{ route('login') }}">...</a>`

If you need to generate URLs in controllers, it’s `Route.makeUrl(routeName)`

Routes are named using the `as()` annotation in `start/routes.ts`, or if you use the `resource()` helper then Adonis gives the generated routes names as well. you can see your routes by running `node ace list:routes`

[Router docs](https://docs.adonisjs.com/guides/routing)

And if you use the `resource()` helper for generating routes, those routes get given names automatically, e.g.:
```
Route.group(() => {
	Route.resource('/invite', 'InvitationsController').apiOnly()
})
	.middleware(['auth', 'IsAdmin'])
	.prefix('/_api')

// generates...

GET|HEAD     /_api/invite ─────────── invite.index › InvitationsController.index
POST         /_api/invite ─────────── invite.store › InvitationsController.store
GET|HEAD     /_api/invite/:id ───────── invite.show › InvitationsController.show
PUT|PATCH    /_api/invite/:id ───── invite.update › InvitationsController.update
DELETE       /_api/invite/:id ─── invite.destroy › InvitationsController.destroy
```
and gives you more predictable URLs and controller method names, so it’s easier to tell what each controller function should do

generating URLs:
```
> Route.makeUrl('invite.show', ['abc123'])
'/_api/invite/abc123'

> Route.makeUrl('invite.show', { id: 'abc123' })
'/_api/invite/abc123'

> Route.makeUrl('invite.show', { id: 'abc123' }, { qs: { q: 'hello world' } })
'/_api/invite/abc123?q=hello%20world'
```

Because model objects have an id property, I believe you can pass a model object as the params object, so instead of:
```
Route.makeUrl('invite.show', { id: invite.id })
```
it’s just:
```
Route.makeUrl('invite.show', invite)
```
This is one of those ways that following the framework conventions can reduce boilerplate
