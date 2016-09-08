Creacion de Ticket con Scaffold

* rails generate scaffold Ticket ticket_id:string film_id:string user_id:string session_id:string date:datetime

* rails generate scaffold User user_id:string email:string name:string password:string wallet:float registration_date:datetime active:boolean admin_role:boolean

* rails generate scaffold Film film_id:string name:string synopsis:text director:string price:integer add_date:datetime active:boolean

* rails generate scaffold Session session_id:string film_id:string info:string

* rails generate scaffold Transactions transaction_id:string user_id:string quantity:float

* rake db:migrate

