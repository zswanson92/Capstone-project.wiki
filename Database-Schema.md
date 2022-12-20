![image](https://user-images.githubusercontent.com/68711430/208727807-d5c9fab5-a562-4672-85e0-768d2e2a3971.png)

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
  image_url string
  stars integer
  created_at datetime
  updated_at datetime
  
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

