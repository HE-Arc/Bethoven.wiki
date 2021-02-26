## Application Routes
|URL| User|Actions|Destinations possible|
|---|---|---|---|
|#/login|Visitor|can login|#/trending|
|#/sign_in|Visitor|can create an account|#/trending|
|#/bet|Everyone| visitor can see the details and user can bet and see the details|#/user,#/user/settings, #/bet/owns, #/trending, #/home, #/user/search, #/bet/create,#/bet/gambled|
|#/user|Everyone|visitor can see the details and the user can see them and follow|#/bet, #/user/settings, #/bet/owns, #/trending, #/home, #/user/search, #/bet/create,#/bet/gambled |
|#/user/settings|User|user can update his profile|#/bet, #/user, #/bet/owns, #/trending, #/home, #/user/search, #/bet/create,#/bet/gambled |
|#/bet/owns|User|user can see the bet that he owns|#/bet, #/user, #/user/settings, #/trending, #/home, #/user/search, #/bet/create,#/bet/gambled |
|#/trending|Everyone|we can see the latest bets|#/bet, #/user, #/user/settings, #/bet/owns, #/home, #/user/search, #/bet/create,#/bet/gambled |
|#/home|User|user can see the bet of his follows|#/bet, #/user, #/user/settings,#/bet/owns,#/trending, #/user/search, #/bet/create |
|#/user/search|Everyone|we can search Bethoven's users|#/bet, #/user, #/user/settings,#/bet/owns,#/trending, #/home, #/bet/create,#/bet/gambled |
|#/bet/create|User|user can create or modifiy bet|#/bet, #/user, #/user/settings,#/bet/owns,#/trending, #/home, #/user/search,#/bet/gambled |
|#/bet/gambled|User|user can see all the bet in which he gambled|#/bet, #/user, #/user/settings,#/bet/owns,#/trending, #/home, #/user/search|