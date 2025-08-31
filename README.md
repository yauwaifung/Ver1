keplookin/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── users.py
│   │   │   ├── services.py
│   │   │   ├── bookings.py
│   │   │   └── payments.py
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── auth.py
│   │       ├── validation.py
│   │       └── security.py
│   ├── alembic/
│   │   └── env.py
│   ├── requirements.txt
│   └── .env
├── frontend/
│   ├── pages/
│   │   ├── api/
│   │   │   └── users/
│   │   │       └── [id].ts
│   │   ├── _app.tsx
│   │   ├── index.tsx
│   │   └── dashboard.tsx
│   ├── lib/
│   │   ├── db.ts
│   │   ├── auth.ts
│   │   └── validation.ts
│   ├── styles/
│   │   └── globals.css
│   ├── public/
│   │   └── favicon.ico
│   ├── package.json
│   ├── tsconfig.json
│   └── next.config.js
└── README.md
