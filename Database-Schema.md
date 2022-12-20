![image](https://user-images.githubusercontent.com/68711430/208552378-79bde076-3d27-420c-b956-b4b697017b74.png)

Table User {
  id integer
  email string
  password string
  bio string
  location string
  full_name string
  created_at datetime
  updated_at datetime
}

Table Business {
  id integer
  userid integer
  name string
  preview_img link
  services string
  hours string
  contactinfo string
  business_site url
  tags string
  created_at datetime
  updated_at datetime
}

Table Reviews {
  id integer
  userid integer
  businessid integer
  review string
  stars integer
  created_at datetime
  updated_at datetime
  
}

Table Images {
  id integer
  reviewid integer
  img_url string
}

Table Likes {
  id integer
  reviewid integer
  userid integer

}

Ref: "User"."id" < "Business"."userid"

Ref: "User"."id" < "Reviews"."userid"

Ref: "Business"."id" < "Reviews"."businessid"

Ref: "Reviews"."id" < "Likes"."reviewid"

Ref: "User"."id" < "Likes"."userid"

Ref: "Reviews"."id" < "Images"."reviewid"
