Marianne Cruzat
---

Marianne Cruzat graduated as a Shuford Entrepreneurship scholar from the Kenan Flagler School of Business. While in school, she was a part of the Adams Apprenticeship program, and learned about venture capital from her time in Hong Kong as a GLOBE scholar. She continued her journey in venture capital through Leob.nyc, where she was both an intern and consultant through 2020. After various business endeavours from 2020-2022, she co-founded Highscore, a company aimed at making cloud-based gaming accessible. [Source: Linkedin.com](https://www.linkedin.com/)

Highscore's main advantages include compatibility and minimizing overhead for gamers. Many games simply don't or won't work on other operating systems, and so game developers have traditionally been forced to use game engines that copmile games automatically (like Unity or UnrealEngine), or just restrict their game to one platform (i.e. Windows but not MacOS/Apple). Since Highscore's solution is cloud-based, it will likely run in a web browser (like Chrome, Firefox, or Edge.) Finally, Highscore is planning on integration with existing gaming services, like Steam, GoG, and Epic. [Source: Highscore.com](https://www.highscore.com/)

Since Highscore will be a subscription service (likely in the $15 - $40 pricepoint) it could help would-be gamers avoid large overhead costs like buying a console, building a computer, or buying a prebuilt computer. [Source: Highscore.com](https://www.highscore.com/)

As I see it, Highscore's main disadvantages include network reliability issues and infrastructure issues. For a variety of reasons, physical distance to servers is the primary bottleneck of internet connections today, and since their servers will start in California, users on the East coast could see latency between 30 ms - 100 ms. That figure could increase for users streaming in HD or 4K resolutions. Compressing data before sending it could help, but would add more software processing latency both on the client side and server side.

Moreover, the infrastructure cost to actually build these servers could be huge depending on the scale. More servers will need to be added as userbase increases to offset these issues, and there's not really a way around that.

Questions to ask:
----
I'm splitting these questions into two parts: less-technical, and more-technical. I'm doing this only because I anticipate (given her background) that Ms. Cruzat may not be as involved in or aware of the technical aspects.

Less Technical
-----
1. Where is Highscore's main funding being secured?
2. Whose idea was it to host a game-streaming service?
3. Why hasn't Steam (for instance, which has its own streaming service) done this already?
4. How far along is Highscore in securing resources (i.e. components, servers, etc...)?
5. What are the main challenges facing Highscore right now, and how can you expect that Highscore will deal with them?
6. What does the timeline look like for the launch of Highscore?
7. What's the expected size of the userbase for Highscore?
8. Does the existence of cloud compute companies and organization imply a broader shift away from personal computing? Why, and what implications does that have?


More Technical
-----
1. What protocols will be used for streaming the games? (I.e. will you use Steam's protocols or some other protocols?)
2. How will user data be stored securely?
3. What services will be used for load balancing and other throughput maximization?
4. How much compute power will be needed to support the expected userbase? Where will that equipment come from?
5. What other ways can throughput be maximized (specifically for game streaming)? I.e. gzip compression, etc...
6. Highscore's website mentioned that the app could be run in a web browser; does that come with any challenges, and if so, what? How were they/are they being resolved? 
