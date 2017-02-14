user.data.states[channel_name]

person
has 100 friends

might be building flowdock, herenow once on that chan

if we do a graph

- got all your friends
- user.getState(user.feed.channel)
- user.update(key, value, chat)

block that collects and aggregates online status

------ complicated push state option

- make a new channel with all the friends (ian's friends)
- they join and update their state in the channel
- ian gets the states of all users

- ian comes online
- ian pings ians friends 
- they ping back and join the new channel

------ don't do it option

- don't use state as a db at all
- rather that wait for state, just get online status
- use db for everything
- rather than (username, email, avatars)

- it's just online: istyping: 
- it can be blank when page is refreshed
- it's like memory

--- kv store option

- get user state from db
- how to do socket.io?

- is this a part of rltm.js?

client.getState() -> XHR state

- by default its pubnub
- could be anything
- could me mongo api request

- can do a demo where it's on the front end

- might even be able to be a plugin

---- what i imagine

- json list of friends
- want to chat


----- request for hippa chat

- everything encrypted with aes