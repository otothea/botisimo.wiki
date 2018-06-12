Below is a list of custom command ideas submitted by the community that you might want to add to your chats. You can create custom commands for your account at botisimo.com/account/commands

# TWITCH

**name:** !followage
**response:**
```
$(fetch https://2g.be/twitch/following.php?user=$(urlencode $(username))&channel=$(urlencode $(js '$(channel)'.replace('#', '')))&format=$(urlencode mwdhms))
```
**usage:** `!followage` -> `otothea has been following botisimo for 8 months, 3 weeks, 3 days, 8 hours, 29 minutes, 39 seconds`

# MIXER

**name:** !followage
**response:**
```
$(username) followed $(countdown $(fetch https://mixer.com/api/v1/channels/$(channelid)/follow?where=id:eq:$(userid) 0.followed.createdAt))
```
**usage:** `!followage` -> `@OtotheA followed 3 months 27 days 4 hours 22 seconds ago`

***

**name:** !followers
**response:**
```
$(channel) currently has $(fetch https://mixer.com/api/v1/channels/$(urlencode $(channel))?fields=numFollowers numFollowers) followers
```
**usage:** `!followers` -> `Botisimo currently has 319 followers`

# ALL PLATFORMS

**name:** !8ball
**response:**
```
$(pick you better believe it! | awww hell nah! | SQUIRREL! | Sure? | I have no clue)
```
**usage:** `!8ball will i win this game?` -> `awww hell nah!`

***

**name:** !shoutout
**response:**
```
Don't forget to follow $(1) over at $(mixer https://mixer.com/$(js '$(1)'.replace('@', '')))$(twitch https://twitch.tv/$(js '$(1)'.replace('@', '')))
```
**usage:**
`!shoutout @otothea` -> mixer -> `Don't forget to follow @otothea over at https://mixer.com/otothea`
`!shoutout @otothea` -> twitch -> `Don't forget to follow @otothea over at https://twitch.tv/otothea`

***

**name:** !gamble
**response:**
```
$[cost $(1 10)] $(pick $(repeat 5 $[give $(1 10)] You broke even +0 | )$(repeat 5 You lost it all -$(1 10) | )$(repeat 5 $[give $(js 1.5 * $(1 10))] You got a return on your investment +$(js .5 * $(1 10)) | )$[give $(js 3 * $(1 10))] You hit the jackpot! +$(js 2 * $(1 10)))
```
**usage:** `!gamble 100` -> `You hit the jackpot! +200`

***

**name:** !roll
**response:**
```
$(js '$(fetch https://rolz.org/api/?$(1 5d6).json details)'.split('+').map(t => parseInt(t.replace('(', '').replace(')', ''))).join(' '))
```
**usage:**
`!roll` -> `4 2 6 3 4`
`!roll 2d12` -> `11 3`

***

**name:** !spin
**response:**
```
$[cost $(1 100)] $(username) pays $(1 100) coins to spin the wheel and $(pick $(repeat 3 wins $(rng $(1 100) $(js 10 * $(1 100))) $[give $(rng $(1 100) $(js 10 * $(1 100)))] | ) loses it all | loses it all)
```
**usage:**
`!spin 50` -> `@OtotheA pays 50 coins to spin the wheel and wins 127`
`!spin` -> `@OtotheA pays 100 coins to spin the wheel and loses it all`