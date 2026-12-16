---
layout: post
title: Solita Developer Manifesto 2026
author: juholei
excerpt: Developer Manifesto is a long-time Solita tradition&#58; a document created by developers for developers telling what we value about our work, what we think is important, how we want to work, and what we expect from others in our work. This blog post details the newest release, Developer Manifesto 2026.
tags:
  - Culture
  - Solita
  - Software development
  - AI
  - Best practices

---

Developer Manifesto is a long-time Solita tradition: a document created by developers for developers telling what we value about our work, what we think is important, how we want to work, and what we expect from others in our work. [The first version](https://dev.solita.fi/2016/02/25/solita-developer-manifesto.html) of it, or at least the first version that has survived the march of time, was created some time in 2015-2016. It has been revised several times over the years, and during the past year we have worked on updating it once again. This blog post details the newest release, **Developer Manifesto 2026**.

## What Developer Manifesto is

The manifesto loosely follows the format of Agile Manifesto. This means that the main points, four cornerstones of the Developer Manifesto, are high-level statements where we compare two things and declare which one of those has more value in our opinion. This does not mean that the other one doesn't have any value in it though: we just value the first one higher.

Each cornerstone is followed by principles related to it that expand upon that topic and make it more tangible. These are statements following the structure “We expect…” / “We hope…” and then further details what the principle means.

Developer Manifesto is supposed to be timeless. It doesn't consider specific technologies or other things that could age quickly. Instead, it focuses on things like understanding what the customer needs, how we work as a team, how we learn and how we work as professional software developers to create value and produce quality work. In my view, the updates done to Manifesto over the years have further polished this idea of timelessness and the way I see it, this is the case with this 2026 update as well.

Developer Manifesto is in some ways bold and courageous: it should challenge us to improve things in our work. That said, it should not be foreign compared to your daily work but have lots of things you already do, while offering something new to work towards. It should be something that guides both individuals and teams towards greatness.

## AI changed everything – or did it?

Generative AI and large language models have shaken up the whole software development industry in recent years. Despite this, AI is not mentioned in the Manifesto. This was a deliberate choice discussed with the group working on the manifesto update and everyone agreed. This does not mean the Manifesto doesn’t consider things related to AI. The new principles are partly created to provide guidance on this topic. It’s just that they also apply to a lot of other things.

Developer Manifesto is mostly about people. Nothing that was previously included in the Manifesto is invalidated by AI. Things that were already there also apply to AI. In my opinion, this validates that we have been able to craft a timeless document with the past updates. Whatever AI-specific things we would add now would only get outdated quickly. AI might have almost completely changed how we do things, but the cornerstones define what we value and should do, and those have not changed. In the end, they might have become even more important in the AI age. On the other hand, if the Manifesto explicitly included things related to AI, it's likely the 2026 version would have become outdated before 2026 has ended.

## The Cornerstones

The four cornerstones upon which our manifesto is built are presented in this section. As already mentioned, under each cornerstone there are principles. I won't detail every principle here in this post, as they are trade secrets ([check here if you want to know more ;)](https://www.solita.fi/join-us/)) but their aim is to expand each cornerstone's message with something tangible you can do. At the same time they should not be overly specific to some single technology so that they would age like milk. For each cornerstone I will also present one example of the related principles. The full manifesto contains 18 principles.

[![Client & end user perspective are more important than fine-tuning technical details](/img/developer-manifesto-2026/client_and_end_user_perspective.png)](/img/developer-manifesto-2026/client_and_end_user_perspective.png)

The first cornerstone we have presents what truly matters: working software that does what the client needs in a way that helps the end users in the best possible fashion. This does not mean that technical details do not matter, but instead that technology itself is not the main thing but what it can do for our clients and users.

It's also worth remembering the fact that most often our clients' personnel involved in projects are not technical. They provide expertise on their domain to us. This means that we need to understand their perspective to achieve what they need, utilizing the best technologies for the job. As our expertise is technology and how to develop software, we then need to bring that to the table through communication. They often can't prioritize things like taking care of technical debt, dependency updates, and how to run software development processes smoothly. So we need to understand their perspective and combine that with our insight of professional software development practices.

Example principle: **We expect you to communicate with your client.** Tell them about your successes and difficulties. If you’re open and honest, you’ll gain your client’s trust and gratitude.

[![Learning & growth is more important than staying in your comfort zone](/img/developer-manifesto-2026/learning_and_growth.png)](/img/developer-manifesto-2026/learning_and_growth.png)

The second cornerstone is about your expertise. You should be willing and excited to learn new things. When you encounter a technical problem in your work, you should research what the best solution is in your current situation. Ask questions and learn also what your client needs and why.

One important thing here is also to remember the structure of the Manifesto. Learning & growth is important, but the other thing also matters: all of us need some comfort zone at times. The principle doesn't mean that we should never be in our comfort zone. What it means instead is that if we never leave it, at some point learning and growth stops happening. It can be quite a personal thing to figure out what is the correct mix of these things.

Example principle: **We expect and value quality.** You want to produce the best possible quality. That drives you to learn new things and to grow as a developer.

[![Participating & helping others is more important than focusing on your own problems](/img/developer-manifesto-2026/participating_and_helping_others.png)](/img/developer-manifesto-2026/participating_and_helping_others.png)

Software development is team work. That's why we value participating and helping others in our project work and in the larger Solita community very highly. We succeed in our projects as a team. There are different ways of contributing in a team and to a community, and one should think what's the way that works for them.

This doesn't mean that one should burn themselves out by taking care of everyone but themselves. Once again, the correct balance between the two sides is important.

Example principle: **We expect you to take care of yourself and your colleagues.** Raise a red flag if you notice something’s wrong. Ask your colleague, project manager, or client for help. If you notice that your colleague is having trouble, help them out!

[![Professional software development is about more than having fun and hacking on things](/img/developer-manifesto-2026/professional_software_development.png)](/img/developer-manifesto-2026/professional_software_development.png)

The final cornerstone is about what professional software development is. Just hacking on things is definitely fun and there is time and place for it, but as software developers we should know and understand how to do our craft professionally. In a way that is maintainable, sustainable in the long run, and results in secure systems that stand the test of time without becoming legacy and hard to work with.

Example principle: **We expect you to tend to the quality of your project.** Make small improvements when working on new features. Propose improvements that might not occur to your client. Remember that someone other than you might eventually be maintaining your project.

## Behind the scenes of the update process

Early in the update process we had a thought: Manifesto is from developers to developers, so it would be natural to use developer tools for it. ”Master data” for Developer Manifesto now lives in an internally accessible git repository. Previous versions were added there so we can use git diff to see what has changed between each version, both in the past updates as well as this new one.

To see what parts of the Manifesto needed updates, we held a survey open to all our developers. There they could vote on every item of the Manifesto whether they agreed with the statement, were neutral towards it, or disagreed with it, and if they wanted, they could also leave comments on each of them. Parts that got a significant amount of 🤷 / 👎🏻 votes were recognized as needing some kind of update. Open comments and “finger on the pulse” were used for figuring out what the issue was and how it should be fixed. General-level open comments were used for recognizing things that should be considered as new additions or otherwise general changes to the Manifesto.

New additions and changes based on the feedback were then workshopped with a group of developers to find the correct wording and tone of voice to convey the message in the best possible way. One important theme in the update was that multiple principles were reworded to further highlight the importance of collaboration. This emphasized the message that was always there by making it clearer.

Two new principles were added in the update:

* **We hope that you guide your client towards sustainable solutions.** Design sustainable software. Monitor resource usage metrics and optimize resource-intensive operations.
* **We expect you to know your tools.** Learn what your tools do and how to use them. Know what they are good for and what are their limitations. Understand what they produce.

The thinking behind these was that sustainability is becoming an increasingly important angle in the solutions we build, but clients may not know what it means or think to ask for it. As software professionals, it is one more angle to consider and bring up to our clients. The topic has many sides to consider, but this principle should give you a tangible starting point.

Understanding how our tools work applies to everything we use, be it editors, IDEs, debuggers, CLI tools, frameworks, or libraries. This does not mean we should read each line of their code, but rather learn and understand what they are used for and why. This topic has become more important than ever because of the rise of AI tools. As professionals, we should understand how LLMs and related tools work, so that we can use them to meet the required level of quality. We need to know when we can trust something and when we cannot, and when utilizing LLMs or agentic tools makes sense and when something else is a better solution. Working with client materials also requires us to understand which tools we may use and which we may not because of data retention and transfer policies or other contractual clauses.

## Conclusion

With this year's update, I think we have once again moved closer to a timeless document detailing what we value in our craft. The importance of collaboration is clearer with the small updates, and the new additions to the principles provide a new way to look at their respective cornerstones.

AI hasn't changed what we value and consider important, but with how much faster software can now be created, the points of the Manifesto are more important than ever. By considering what we should do and why through the lens of the Manifesto, we should have a better understanding of what needs to be done. After all, speed means nothing if we are doing the wrong things.