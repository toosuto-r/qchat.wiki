# System

## Help
```
"\\h "| "help"
"\\i "| "info"
"\\u "| "users"
"\\q "| "quit"
"\\c "| "colour"
```

## Admin
```
"\\a "| "add"
"\\n "| "newchat"
"\\d "| "delete"
"\\k "| "kick"
```

## Fun
```
"\\o "| "ostracise"
"\\y "| "(y)"
"\\e "| "emoji"
"\\g "| "game"
"\\v "| "volume"
"\\me"| "action"
"\\t "| "topic"
"\\p "| "poll"
"\\uv"| "upvote"
"\\dv"| "downvote"
"\\w "| "wallet"
"\\wt"| "wallettable"
"\\wp"| "walletplot"
```

# Bots
Commands that call upon the worker process.
```
"\\ne"| "news"
"\\bc"| "bitcoin"
"\\df"| "define"
"\\st"| "stock"
"\\an"| "antonym"
"\\sn"| "synonym"
"\\ud"| "urbandictionary"
"\\wk"| "wikipedia"
"\\rh"| "rhymes"
"\\tv"| "streaming lookup"
```

## Last FM
The worker process leverages the [Last FM API](https://www.last.fm/api) in order to return various music stats about a user. All requests are handled by commands prefixed with `\\ml`, if no arguments are passed the user will see a help message on how to use this functionality. It is only possible to request stats from users who have added their Last FM username to the chat cache.

### Add username
If you have a Last FM account you can add it to the chat cache with:
```
\ml user=<lfm_name>
```
Subbing `<lfm_name>` for your Last FM username. Last FM usernames are kept private from other chat users.

### Now Playing/Last played
To request the most recent song played by a user the following command must be specified:
```
\ml <username>
```
If the song is currently playing the returned message will specify this.

### Top by Category
The API allows requests to me made for the users top item in several categories over a range of periods.  
The allowed categories are: `tracks`, `artists` and `albums`.  
The allowed periods are: `overall`, `7day`, `1month`, `3month`, `6month` and `12month`

A request may look like:
```
\ml <USER>{&<FILTER>{&<PERIOD>}}
```
Where correct order is required.

### Chart
You may also request the top 5 per category using chart requests. These default to amalgamated results for the entire cached user list unless a username is specified, filtering the results.  
The allowed categories are: `tracks`, `artists` and `albums`.  
```
'\ml chart{&<USER>}{&<FILTER>}'
```

### Scrobbles
The total number of scrobbles (song plays) for all cache users may be returned with a scrobble request, which also allows for filtering by username.
```
\ml {<USER>&}scrobbles
```