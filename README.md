![Ranjith K — Backend Engineering and Applied AI](https://raw.githubusercontent.com/Hawkayee/Hawkayee/main/assets/profile-header.svg)

I'm a final-year Computer Science and Engineering (IoT) student at VIT Vellore. I build backend services in Java and search applications in Python. My recent projects explore how software behaves when two people book the same seat or ask the same question in different words.

[Connect on LinkedIn ↗](https://www.linkedin.com/in/ranjith-kathirvel-rk/)

## Featured work

### [Event Ticket Booking System ↗](https://github.com/Hawkayee/TicketBookingSystem)

Two customers can click the same seat before either sees the other's selection. I used PostgreSQL row locks to let one customer hold the seat during checkout. If the hold expires, the seat becomes available again. The React seat map receives availability updates through server-sent events.

**Built with** `Java` · `Spring Boot` · `PostgreSQL` · `RabbitMQ` · `React`

### [Semantic Search Cache ↗](https://github.com/Hawkayee/Trademarkia_Project)

I built a search API for the 20 Newsgroups collection with a cache that recognizes similar questions. It compares sentence embeddings to decide whether to reuse an earlier result. When a query needs a fresh search, FAISS retrieves relevant documents from the collection.

**[Try the Semantic Search demo ↗](https://hawkayee-semantic-search.streamlit.app/)**

**Built with** `Python` · `FastAPI` · `SentenceTransformers` · `FAISS` · `Docker`
