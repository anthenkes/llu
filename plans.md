## Language Choice

Natural choice is javascript/typescript for the easy of web page use.

**Backend** - Node.js
**Frontend** - Next.js
**Database** - Postgress with prismaORM


**Phase 1 (MVP board)**
1. Entra login
2. Create trade post (haveDate + wantDates)
3. Browse/filter trades
4. Basic contact (Teams or email)

**Phase 2 (matching + notification)**
1. Nightly job (or every 10 min) to compute new matches
2. Send email only for new matches
3. “Matches” page + resolve button
This avoids websockets and keeps  infra simple.



SAMPLE DB WITH TRADES IN MIND

User
id
email
name
tenantId
role (USER | ADMIN)
team (ED NURSE | ED TECH)
createdAt

TradeRequest
id
authorId (User)
team (ED_NURSE | ED_TECH | ...)
status (OPEN | PAUSED | CLOSED)
notes
createdAt
updatedAt

TradeSlot
id
tradeRequestId
kind (HAVE | WANT)
date (Date-only)
shiftType (DAY | NIGHT or whatever you use)
createdAt


Optional tables:

TradeMatch
id
team
tradeAId
tradeBId
status (ACTIVE | DISMISSED | RESOLVED)
createdAt
unique constraint on (tradeAId, tradeBId) normalized order

NotificationPref
userId
emailEnabled (bool)
frequency (INSTANT | DAILY | OFF)
createdAt

MatchDelivery
id
matchId
userId
deliveredAt