# WordPress

## Hooks

- WordPress hooks refer to two things – actions and filters.

- In a broad sense, hooks enable us to literally hook into parts of the WordPress page lifecycle to retrieve, insert, or modify data, or they allow us to take certain actions behind the scenes.

## Actions

- The simplest definition of an action is that they indicate that *something has happened*.

- They are basically certain points during the WordPress lifecycle in which you can introduce your own functionality. So, you have the ability of making something happen while a page is loading.      

- The fundamental thing with actions is understanding the order in which they fire and hooking at the appropriate point during the execution.
    > For e.g. Novice developers would often hook into the `init` action far too often. There are times when this is actually appropriate – but, say you wanted to do something just before getting the posts, then `pre_get_posts` would be the more relevant hook for this. 


## Filters
