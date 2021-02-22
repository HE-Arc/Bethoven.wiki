# Design
The mockups represent a first draft of the general design of the application. It is used to define the scope and core functionnalities of Bethoven.\
It should be taken as a guideline rather than a strict guide to follow.

## global application
The Application is regrouped in 6 principal views :
* Feed
  * trending
  * home
  * my bet
* Bet creation
* Bet detail 
* User profile
* User settings
* Search friends

The register view and the login/logout mecanism is not represnted as there can be solutions adapted natively in django and authentication is a standard issue.

<p align="center">
  <img src="img/global_mockups.png" />
<br>Global view
</p>

## Feed
The feed view is the principal view of the app. This view can be populated with different bets (home, my bet, trending) with different API calls from VueJS to the backend. 
<p align="center">
  <img src="img/feed.png" />
<br>Feed view
</p>\
The bets are in a "neverending" feed, which means that as long as the user scrolls, the app continues to do API calls and provide new bets as necessary. (See reddit, facebook, etc...)

## Bet creation
A bet can be created from the bottom menubar.
<p align="center">
  <img src="img/new_bet.png" />
<br>Bet creation
</p>\
The bet creation view is a form that makes the user prepare a bet to put online. It is straightforward. A bet is composed of a title, a desc, and a two choices.

## Bet detail
A bet card can be clicked anytime to see it in detail. From the detailed vue, a user can easily bet.
<p align="center">
  <img src="img/bet_detail.png" />
<br>Bet details
</p>\
This view is also used by the creator of the bet to close it (closing a bet means that no user can bet anymore, it is pending for result) and to reveal the winner via a little popup not shown here.

## User settings
The user settings are used to change the user details.
<p align="center">
  <img src="img/user_settings.png" />
<br>User settings
</p>\
The "buy betcoins" is used to simulate a false economy using the virtual money "betcoin". for this little app, the money is acquired by clicking this button.

## User profile
The user profile is an "advanced feature" view (might not be as complete in the final released version) whose purpose is to showcase a particular user.
<p align="center">
  <img src="img/user_profile.png" />
<br>User profile
</p>\
The profile is used to follow someone, spy on this user's follows, and eventually have informations such as statistics (a little preview of the possibility of having leaderboards) and bet history (to rebound into the bets).

## Search friend
The search friend view is used to find known friends on the app.
<p align="center">
  <img src="img/search_friend.png" />
<br>Search friend
</p>\
The view is necessary to find someone outside of the "trending" feed - for example, when a user joins the app knowing another user and wanting to add him to his feed instantly.

## Approved
THESE MOCKUPS ARE APPROVED. (source : see the stamp below)
<p align="center">
  <img src="img/approved.png" />
</p>\
THIS PROJECT IS APPROVED. (source : see the stamp above)

## More
For more details about the planification of functionalities implementations, please see the [specifications](Cahier-des-charges)