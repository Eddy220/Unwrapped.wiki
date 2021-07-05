# Users
- Log in - POST /api/session
- Log out - DELETE /api/session
- Sign up - POST /api/users
- Profile - GET /api/users/me/session
- Profile update - POST /api/users/me/session
- User search - GET /api/users/:id
- Friend search - GET /api/users/:id/friends

# Lists
- Create giftlist - POST /api/giftlists
- Read all giftlists - GET /api/giftlists/all/user/:id
- Read one giftlist - GET /api/giftlists/one/user/:id
- Update giftlist - PATCH /api/giftlists/:id
- Delete a giftlist - DELETE /api/giftlists/:id

# Gifts
- Add a gift to giftlist - POST /api/gifts/:giftlistid
- Remove a gift from giftlist - DELETE /api/gifts/:giftid
- Update a gift from giftlist - PATCH /api/gifts/:giftid 
- View gifts from giftlist - GET /api/gifts/:giftlistid

# Friends
- Get friendslist - GET /api/friends/:userid
- Add a friend to friendlist - POST /api/friends
- Delete a friend to friendlist - DELETE /api/friends/:friendid
