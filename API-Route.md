## API Route

|URL|Resources|Action|Data|Description|
|---|---|---|---|---|
|---|---|---|---|---|
|[...]api/user/{ID_User}/bet|Bet|GET|{}|Return all user's bet|
|[...]api/bet/feed|Bet|GET|{}|Return all followed user's bets|
|[...]api/bet|Bet|GET|{}|Return last ten bets|
|[...]api/bet/{ID_Bet}|Bet|GET|{}|Return a specific bet|
|[...]api/bet|Bet|POST|{title=XX,description=XX,yes=XX,no=XX}|Create a bet|
|[...]api/bet/{ID_Bet}|Bet|POST|{amount=XX,choice=X,user_id=XX}|Place a bet|
|[...]api/bet/{ID_Bet}|Bet|PUT|{title=XX,description=XX,yes=XX,no=XX}|Update a specific bet|
|[...]api/bet/{ID_Bet}|Bet|PATCH|{close=true}//{win=1}|Set a bet to close or give winner|
|[...]api/bet/{ID_Bet}|Bet|DELETE|{}|Delete a specific bet|
|---|---|---|---|---|
|[...]api/user|User|GET|{}|Return all users|
|[...]api/User/{ID_user}|User|GET|{}|Return a specific user|
|[...]api/bet/{ID_Bet}/owner|User|GET|{}|Return a specific user with bet ID|
|[...]api/user|user|POST|{passw=XX,email=XX,uname=XX}|Create a user|
|[...]api/user/{ID_User}|User|PUT|{passw=XX,email=XX,uname=XX}|Update a user|
|[...]api/user/{ID_User}|User|PATCH|{amount=XX}|Update amount of specific user|
|---|---|---|---|---|
|[...]api/bet/{ID_Bet}/comment|Comment|GET|{}|Return all comment of a bet|
|[...]api/bet/{ID_Bet}/comment/{ID_Comment}|Comment|GET|{}|Return a specific comment|
|[...]api/bet/{ID_Bet}comment|Comment|POST|{text=XX}|Create a comment link with a bet|

<!-- |---|---|---|---|---|
|[...]api/coin/{ID_User}|BetCoin|GET|{}|Return number of betcoin for specified user|
|[...]api/coin|BetCoin|POST|{amount=XX}|Replace old value by new value of betcoin for specified user 
|[...]api/coin/{ID_User}|BetCoin|PUT|{amount=XX}|Update amount of betcoin with addition of old and new value(New value can be negative)| -->