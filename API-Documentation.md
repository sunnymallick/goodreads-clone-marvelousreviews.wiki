# 📼API ROUTES📼

Goodviews will use the following API routes to dynamically update the page for the user for specific features.

## Reviews
        A logged in user may comment or delete one of their reviews dynamically without a page refresh.
            *POST /api/reviews/:id
            *DELETE /api/reviews/:id

## Likes
        A logged in user may "like" a movie dynamically without a page refresh.
            *POST /api/likes/:id
            *DELETE /api/likes/:id

## Dislike: 
        A logged in user may "dislike" a movie dynamically without a page refresh.
            *POST /api/dislikes/:id
            *DELETE /api/dislikes/:id