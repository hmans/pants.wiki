A couple of things to keep in mind when writing #pants code. Mostly for myself, but also for you if you want to start hacking #pants. :)

##### Never assume `Post#user` is actually available.

`User` records are only created for #pants users, so we may have received a new `Post` through a webmention coming from a non-#pants site. In other words: whenever you're rendering a post, _check_ if the user is available before accessing its attributes.