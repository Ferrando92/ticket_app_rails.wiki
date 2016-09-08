
ActiveRecord::Schema.define(version: 20160908144346) do

  create_table "films", force: :cascade do |t|
    t.string   "film_id"
    t.string   "name"
    t.text     "synopsis"
    t.string   "director"
    t.integer  "price"
    t.datetime "add_date"
    t.boolean  "active"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end

  create_table "sessions", force: :cascade do |t|
    t.string   "session_id"
    t.string   "film_id"
    t.string   "info"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end

  create_table "tickets", force: :cascade do |t|
    t.string   "ticket_id"
    t.string   "film_id"
    t.string   "user_id"
    t.string   "sesion_id"
    t.datetime "date"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end

  create_table "transactions", force: :cascade do |t|
    t.string   "transaction_id"
    t.string   "user_id"
    t.float    "quantity"
    t.datetime "created_at",     null: false
    t.datetime "updated_at",     null: false
  end

  create_table "users", force: :cascade do |t|
    t.string   "user_id"
    t.string   "email"
    t.string   "name"
    t.string   "password"
    t.float    "wallet"
    t.datetime "registration_date"
    t.boolean  "active"
    t.boolean  "admin_role"
    t.datetime "created_at",        null: false
    t.datetime "updated_at",        null: false
  end

end