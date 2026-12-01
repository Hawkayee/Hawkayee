# Ranjith K

**Backend engineering & applied AI** · B.Tech Computer Science and Engineering (IoT), VIT Vellore

I build search tools in Python and backend services in Java. Two questions behind my recent work: can a search engine reuse a result when someone rephrases a query? And what happens when two customers try to book the same seat?

[Connect on LinkedIn](https://www.linkedin.com/in/ranjith-kathirvel-rk/)

## Selected projects

### [Semantic Search Cache](https://github.com/Hawkayee/Trademarkia_Project)

A search API for the 20 Newsgroups dataset. I built a cache that compares the meaning of incoming queries with earlier ones, so a differently worded search can reuse an existing result. The project combines sentence embeddings, FAISS vector search and Gaussian mixture clustering.

`Python` · `FastAPI` · `SentenceTransformers` · `FAISS` · `Docker`

### [Event Ticket Booking System](https://github.com/Hawkayee/TicketBookingSystem)

An event booking app with a live seat map. When two customers select the same seat, PostgreSQL row locks protect the reservation. Temporary holds expire if checkout is abandoned, and server-sent events update availability for other customers.

`Java` · `Spring Boot` · `PostgreSQL` · `RabbitMQ` · `React`
