{\rtf1\ansi\ansicpg1252\cocoartf2709
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Gym Membership Reminder Automation (n8n)\
\
Automated reminder system to notify gym members via email before their membership expires.\
\
## \uc0\u55357 \u56615  Tech Stack\
- n8n (self-hosted, free)\
- Google Sheets\
- Gmail SMTP\
\
## \uc0\u55357 \u56960  Features\
- Auto calculate membership end date\
- Send reminder email H-4 before expiry\
- Personalized motivation message based on fitness goals\
- Anti-spam mechanism (REMINDER_SENT flag)\
- Fully no-code / low-code workflow\
\
## \uc0\u55357 \u56522  Data Source\
Google Sheets with fields:\
- NAME\
- EMAIL\
- START_DATE\
- PERIOD_MONTH\
- END_DATE (auto)\
- GOALS\
- REMINDER_SENT\
\
## \uc0\u55358 \u56800  Logic Flow\
Manual Trigger \uc0\u8594  Read Sheet \u8594  Date Filter \u8594  Message Motivation \u8594  Send Email \u8594  Update Reminder Status\
\
## \uc0\u55357 \u56567  Screenshots\
See `/screenshots` folder.\
\
## \uc0\u55357 \u56541  Notes\
This project was built as part of a bootcamp assignment and designed to be production-ready using only free tools.\
}