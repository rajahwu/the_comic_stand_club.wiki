# The Comic Stand Club DB
![The_Comic_Stand_Club](https://github.com/rajahwu/the_comic_stand_club/assets/88601551/05545c54-406a-4b99-8e47-f9421903ab5d)


[See Docs](https://dbdocs.io/rajahwu/The_Comic_Stand_Club)

|Users | |
|----------- | ----------- |
| id | int, pk |
| email | varchar |
| hashed_password |


| Clubs | |
|----------- | ----------- |
| id | int, pk |
| name | varchar |
| description | varchar |
|image_url | varchar |
| owner_id | int |

| ClubMemberships | |
|----------- | ----------- |
| id | int |
| club_id | int |
| user_id | int |

| Stands | |
|----------- | ----------- |
| id | int, pk |
| name | varchar |
| description | varchar |
| characters | varchar |
| user_id | int |

| Forums | |
|----------- | ----------- |
| id | int, pk |
| name | varchar |
| description | varchar |
| club_id | int |
| public | bool |

| Comments | |
|----------- | ----------- |
| id | int, pk |
| text | varchar |
| user_id | int |

| ForumComments | |
|----------- | ----------- |
| id | int, pk |
| forum_id | int 
| comment_id | int |

