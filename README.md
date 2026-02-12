🗣 Gossip Project (Rails Database Modeling)
📖 Description

The Gossip Project is a Ruby on Rails application designed to model the database of a social network where users can share gossips, comment on them, like them, and exchange private messages.

The main goal of this project is to practice:

Database modeling

ActiveRecord associations

Join tables

Polymorphic associations

Seeding data with Faker

🧱 Models
👤 User

Attributes:

first_name :string

last_name :string

description :text

email :string

age :integer

Associations:

belongs_to :city

has_many :gossips

has_many :comments

has_many :likes

has_many :sent_messages, class_name: "PrivateMessage"

🏙 City

Attributes:

name :string

zip_code :string

Associations:

has_many :users

🗞 Gossip

Attributes:

title :string

content :text

Associations:

belongs_to :user

has_many :gossip_tags

has_many :tags, through: :gossip_tags

has_many :comments

has_many :likes, as: :likeable

🏷 Tag

Attributes:

title :string

Associations:

has_many :gossip_tags

has_many :gossips, through: :gossip_tags

🔗 GossipTag (join table)

Associations:

belongs_to :gossip

belongs_to :tag

💬 Comment

Attributes:

content :text

Associations:

belongs_to :user

belongs_to :gossip

has_many :likes, as: :likeable

(Optional polymorphic comments on comments)

❤️ Like (polymorphic)

Associations:

belongs_to :user

belongs_to :likeable, polymorphic: true

Can like:

a Gossip

a Comment

✉️ PrivateMessage

Attributes:

content :text

Associations:

belongs_to :sender, class_name: "User"

has_many :recipients

has_many :users, through: :recipients

📬 Recipient (join table)

Associations:

belongs_to :private_message

belongs_to :user

⚙️ Setup
bundle install
rails db:create
rails db:migrate
rails db:seed

🧪 Rails Console Examples
rails console

User.first.gossips
Gossip.first.tags
Gossip.first.comments
User.first.likes
PrivateMessage.first.users

🎯 Learning Objectives

Design a relational database schema

Use has_many / belongs_to / through associations

Use polymorphic associations

Seed realistic data with Faker

Query relationships with ActiveRecord

🚀 Possible Improvements

Authentication system

User profiles

Search filters (by city, tags, likes, date)

Web interface (controllers & views)

Notifications