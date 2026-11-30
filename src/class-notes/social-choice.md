---
layout: class-notes
title: "Social Choice"
tag: "social-choice"
---

## Activity (20 minutes)

**Goal.** Show that different voting rules can give different winners from the
same preferences. This doubles as a revision-topic vote.

**The deck.** There is a write-on deck at
[/decks/social-choice/main.pdf](/decks/social-choice/main.pdf): a ballot table
for the rankings, then the same votes counted three ways side by side, so the
disagreement is visible on one page.

Every slide of the deck names the numbered section of the notes it is reading,
and the last slide gathers them into one table, marks what is examinable and
sets the reading for the next class. A "While you play" slide carries the rules:
leave it up while the room plays.

Before the class, create a poll on <https://stablevoting.org> with every topic
in the course, and put its link on the screen. Students vote there on their
phones, ranking every topic. The site's winner is the topic we revise.

To keep the mathematics small, take the site's top three topics as \(A\), \(B\)
and \(C\). Ask for a show of hands for each of the six ways of ordering those
three, and write the counts into the ballot table on slide 3. Then count them
three ways by hand on slide 4: first choices, Borda and head to head. Ask
whether the three counts agree with each other and with the site. Slide 6 asks
the room for properties a good way of voting should have, which leads into
Arrow's impossibility theorem.

## Discussion (20 minutes)

Work through the Social Choice chapter.

Discussion Point: **After the definition of Majority rule ask how these apply to
the revision topic choice.**

Discussion Point: **After the condorcet method and the borda method definitions
ask which one they feel was used by stablevoting.org?**

**Close on the last slide.** It names what the class was reading and sets the
reading for next time. Then run the quick quiz from the [Social Choice topic
page](/topics/social-choice.html): five questions on the screen, answered by a
show of hands. It takes five minutes and tells us both what landed.

## Answers for the deck

Every page of the deck with its boxes completed is at the foot of this page.
The pages below fill the ballots and the three counts with the example from
Question 1 on the exam page, so the Borda arithmetic is written out in full
(\(2 \times\) first places \(+\; 1 \times\) second places). The room's own
counts replace these in class. In the example, nine students rank three
topics: four say \(A \succ B \succ C\), three say \(B \succ C \succ A\) and two
say \(C \succ B \succ A\).

**First choices.** \(A\) has 4, \(B\) has 3, \(C\) has 2, so \(A\) wins.

**Borda**, with 2 points for a first place, 1 for a second and 0 for a third,
so a topic scores \(2 \times\) its first places \(+\; 1 \times\) its second
places. \(A\) is first on 4 ballots and second on none: \(2 \times 4 + 1 \times
0 = 8\). \(B\) is first on 3 and second on \(4 + 2 = 6\): \(2 \times 3 + 1 \times
6 = 12\). \(C\) is first on 2 and second on 3: \(2 \times 2 + 1 \times 3 = 7\).
So \(B\) wins.

**Head to head.** \(B\) beats \(A\) by 5 to 4, \(C\) beats \(A\) by 5 to 4, and
\(B\) beats \(C\) by 7 to 2. So \(B\) beats everyone and is the Condorcet
winner. On the deck these go into a grid where each cell counts how many rank
the row above the column, so the Condorcet winner is the row that beats every
column.

**Why they disagree.** Counting first choices looks only at the top of each
ballot and throws the rest away, so it cannot see that \(A\) is *last* for five
of the nine students. Borda and the head-to-head comparisons both use the whole
ranking, and both pick \(B\), the topic that no group actively dislikes. That is
the argument for recommending one of those two for the class vote.

**What makes a good way to vote.** The four properties in Arrow's theorem are
unrestricted domain (every set of rankings is allowed), Pareto efficiency (if
everyone prefers \(x\) to \(y\), so does the group), independence of
irrelevant alternatives (the group's ranking of \(x\) and \(y\) depends only on
how people rank \(x\) against \(y\)) and non-dictatorship. The room will
suggest others, such as anonymity or majority rule between two topics; steer
towards these four, then state the theorem: with three or more topics, no
method has all of them.

## From the activity to the exam answer

The activity above is written up as a marked exam question: **Question 1 (the in-class activity)** on the [Social Choice](/topics/social-choice.html) page, with a full worked solution. Closing the loop here is the step that helps students who find exams hard: work through that question together, or set it as the immediate follow-up, so they see the game they just played turned into a full-mark answer.
