# AM Store

An online store with a customer side and an admin dashboard. It is built with Vue 2 and Firebase.

Live demo: https://am-store-five.vercel.app/home

## Features

Customer side

- Sign up and log in with email and password
- Product list, product details, and a search box
- Cart saved in Firestore
- Checkout form with a payment choice. The Visa fields show only when Visa is picked.
- Order list and order details
- Contact form
- English and Arabic

Admin side (accounts with the `admin` role go here after log in)

- Users list
- Orders list and order details
- Products: add, edit, and delete. Product images are uploaded to Firebase Storage.
- Categories
- Contact messages
- Profile settings

## Tech stack

- Vue 2.6, Vue Router 3, Vuex 3, vue-i18n
- Element UI, Tailwind CSS 3, Vuelidate
- Firebase 8 (Auth, Firestore, Storage, Analytics)
- Jest for unit tests

## Getting started

Prerequisites: Node.js and npm, and a Firebase project with Auth, Firestore, and Storage turned on.

The Firebase settings are in `src/Firebase.js`. Replace them with the settings of your own Firebase project.

```bash
npm install
npm run serve      # dev server
npm run build      # production build in dist/
npm run lint       # run ESLint
npm run test:unit  # run the unit tests
```

## Project structure

```
src/
  components/   shared UI (header, footer, login, sign up, sidebar)
  views/user/   customer pages
  views/admin/  admin pages
  languages/    en.json and ar.json
  router/       routes and Vuex store
  Firebase.js   Firebase setup
```

## Author

Andrew Melad: https://github.com/AndrewMelad108
