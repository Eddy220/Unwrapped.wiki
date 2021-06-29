# Users
- Log in - POST /api/session
- Log out - DELETE /api/session
- Sign up - POST /api/users
- Profile - GET /api/users/me/session
- Profile update - POST /api/users/me/session
- User search - GET /api/users/:id
- Friend search - GET /api/users/:id/friends

# Lists
- Create giftlist - POST /api/giftlist
- Read giftlist - GET /api/giftlist/:id
- Update giftlist - PATCH /api/giftlist/:id
- Delete a giftlist - DELETE /api/giftlist/:d

# Gifts
- Add a gift to giftlist - POST /api/giftlist/:id/gifts/:id
- Remove a gift from giftlist - DELETE /api/giftlist/:id/gifts/:id
- Update a gift from giftlist - PATCH /api/giftlist/:id/gifts/:id
- View gifts from giftlist - GET /api/giftlist/:id/gifts