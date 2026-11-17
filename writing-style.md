# How i write a blog post

This is the reference for writing posts on this site, for me and for any AI helping me draft. The first half covers the craft: what makes a post feel alive, and how to get the reader to feel what i felt while building the thing. The second half covers the rules: the voice, the numbers, the formatting and the things never to do.

The rules keep a post correct, but it's the craft that gets people to read it to the end.

---

# Part one: the craft

## The post is a story about being confused, then not

Every good technical post i've written has the same shape underneath. I wanted something, it didn't work, i didn't know why, i went looking, i was wrong for a while, and then i found it. That's a story. It has a want, an obstacle, wrong turns and a moment where things click.

A post that only lists what i did ("i added huge pages, boot went from 28 s to 6.6 s") throws all of that away. The reader gets the answer without the question, so it doesn't stick. The same fact told as a story stays:

> The boot took 28 seconds. On a machine that boots Ubuntu in ten. My first guess was memory, so i gave it 4 GiB instead of 512 MiB. Nothing. Then i counted VM exits during boot, and there were 1.9 million of them.

Now the reader *wants* to know what those exits were. That pull is what carries someone through 20,000 words.

So before writing, i ask: **what did i want, what got in the way, and where was i wrong?** If i can't answer that for a section, the section is a list, and it either needs its story found or it should be cut.

## Write from inside the moment

The most common mistake in technical writing is telling it from the end, as if i always knew the answer. I didn't. When i hit the 28 second boot, i didn't know about EPT faults or hugetlbfs. I was staring at a slow VM and guessing.

Write from that position. Let the reader stand where i stood:

- Show the output **before** explaining it. Paste the log, the `perf` line or the error, and let them look at it for a second the way i did.
- Say what i thought it meant at first, even when that was wrong.
- Say what i tried, and what happened.
- Only then explain what was really going on.

This order (see it, guess, test, understand) is how debugging feels. When the post follows it, the reader gets the same small hit of "ohhh" that i got, and that feeling is why people read this kind of post.

## Keep the wrong turns

The dead ends are not noise. They're the most honest and most useful part:

- the benchmark that measured the wrong thing because one getter hogged the lock;
- blaming the single thread, then slot teardown, when it was rows per claim the whole time;
- the VMGenID test that passed on the old image, which had no VMGenID at all;
- warm GPU VMs, which i was *sure* would fix throughput, and which didn't.

A reader who's been in the same spot sees themselves in these, and it makes the final fix believable. A post with no wrong turns reads like marketing. It also teaches less, coz the wrong guess is usually the one the reader would have made too.

## Let the emotion through, in small doses

Building this stuff is emotional. There's dread when the boot prints nothing. There's the specific frustration of a GPU reading `0xffffffff` and looking dead when it isn't. There's the joy of `vector-add ok` printing on the first try, and the slightly unhinged happiness of scanning 14,803 MiB of VRAM and finding zero nonzero words.

Say it. Briefly, honestly, in my own words:

- "This went from 'this is amazing' to 'why is my macbook dying' to 'ok this is actually amazing' in a single day."
- "I was so sure warm VMs were the answer."
- "Not a single nonzero word. The reset left VRAM all zeros."
- ":sob:" when something was actually painful.

One line is enough. Name the feeling, then get back to the work. The emotion is seasoning, so if every paragraph has an exclamation, none of them land.

## Build tension, then release it

A long post needs rhythm. Each section should open a small question and close it, and some sections should leave a bigger question open for later.

- **Open loops.** "Remember this, it comes back hard later." Then, when the per-process MMU notifier wall shows up in the jobs-a-second section, the reader recognises it, and that recognition is satisfying.
- **Raise the stakes slowly.** One VM booting. Then a hundred. Then a thousand on one host. Then 1,586 jobs a second. Each step is a bigger version of the last question.
- **Let the big number land.** After a long chase, give the result its own short paragraph. "1,584 a second." The table can come after.
- **Vary sentence length.** Long sentences carry an explanation along. Short ones stop the reader. Use the short ones when something important happens.

## Teach the theory at the moment it's needed

I explain the theory as i go, never in a block at the start. The reader doesn't care what an EPT is until their VM is slow. At that moment they care a lot.

So the explanation comes *right after* the problem shows up, in plain words, and only as deep as it needs to go to understand the fix:

> Each first touch of a page in the guest is an exit: the CPU stops the guest, KVM finds the host page, fills in the second-level page table, and resumes. With 4 KiB pages, booting touches hundreds of thousands of them.

Then back to the story. Someone who already knows it skims two lines. Someone who doesn't has just learned how virtualization works, without noticing they were being taught.

## Respect the reader

Imagine the reader as a friend who codes, is curious and smart, and doesn't know my specific corner. Talk to them like that.

- Don't talk down. Explain once, clearly, and trust them.
- Don't show off. A big word or a dense paragraph that only i understand impresses nobody.
- Don't waste their time with filler openers, recaps or "as mentioned above".
- Give them enough to actually build it: the real syscall, the real config option, the real command. A reader who finishes should be able to try it.

## Write it like i'd tell it

Read the draft out loud. If a sentence is something i'd never say to a friend over coffee, rewrite it.

My voice is casual and a bit messy, and it should stay that way. "Hey, how's it going ?" at the top. Lowercase "i" sometimes. "coz", "btw", "imo", "lol". A space before the question mark. These little quirks make it sound like a person and not a press release. Don't clean them all up.

But casual doesn't mean sloppy about facts. The jokes are loose and the numbers are exact.

## Endings

Don't end with a list of lessons. A post earns its ending by having been a good story. End with:

- what the whole thing adds up to, in a few plain, factual lines;
- the numbers table, for people who scrolled straight down;
- what's not done yet, and what i'm curious about next;
- sources.

The reader can draw their own lessons. Spelling them out reads like a school assignment.

---

# Part two: the rules

## What a post is

- **One long article you can sit down and read,** about one thing i built or debugged, start to finish, in the order it happened. Not a changelog or a summary.
- **Long is fine.** Take the space the topic needs. If a part only has room to say *that* something happened, give it more room or cut it.
- **One continuous flow.** Never "Round 1", "Run A", "Part 3", "Step 2", and never "in part N" references. Name the thing instead: "the huge pages fix", "the boot profile".

## Voice

- **First person throughout:** what *i* did, why, what broke, what i measured.
- **No lecturing.** No "you should", no "always do X", no closing advice lists.
- **Humour stays light:** about one aside per section at most.

## Things that make a post read as AI slop

Never use these, in headings or in prose:

- **Slogan headings:** "RAM is a file, not just memory", "The cheapest VM is the one you already have", "Count syscalls, not just samples".
- **"X, not Y" punchlines:** "Every limit was a wait, not work."
- **One-line morals closing a paragraph:** "Measure before you fix.", "An idle device can look dead."
- **Takeaway blocks:** "> If you're building your own:", "Key takeaways", "Lessons learned", "What i'd do again".
- **Filler:** "In this post we will explore", "Let's dive in", "It's worth noting that".
- **Hype:** "blazingly fast", "game-changing", "incredibly powerful".

## Headings

- **Plain and literal:** "Guest memory as a memfd", "The systemd console timeout", "Passing the GPU through with VFIO", "The nvidia-smi segfault", "The foreign-key lock pileup".
- **Numbers are fine when they're the topic:** "28 seconds, and counting VM exits", "GPU jobs: 2.1 to 26.9 a second".
- **`#` for big chapters only.**
- **Usual opening:** Intro → Why i built it → What i used → the theory → The overall design (a mermaid diagram).
- **Usual closing:** What the numbers say → The numbers → End notes → Sources.

## Numbers and evidence

- **Every claim is measured, shown, sourced, or clearly my opinion.** Never invent a number.
- **Absolute values next to ratios:** "440 → 732 jobs a second", "p95 15 ms → 23 s".
- **State the setup:** hardware, kernel version, release build, number of runs, ranges like "176–182 MiB/s".
- **Tables for comparisons,** with columns labelled by what changed ("Before / After", "Fresh VM / Reused"). Bold the number that matters.
- **Show raw output:** console lines, `perf` symbols, `pg_stat_statements` rows, `strace -c` counts.
- **Say how i found it:** `perf stat -e 'kvm:*'`, `top -H`, kprobes, live `pg_stat_activity`.
- **Keep the caveats:** "I read that in KVM's source rather than proved it with a test."
- **Real API names only,** and never invent code.
- **Before publishing, ask of every table (from Brendan Gregg):**
  - Why not double?
  - Was it tuned?
  - Did it break limits?
  - Did it error?
  - Does it reproduce?
  - Does it matter?
  - Did it even happen?

## Formatting

- **Frontmatter:** `title`, `date`, `slug`, `description`, `categories: [blogs]`, `tags`.
- **Code:** code blocks for logs, commands and config, and inline code for every symbol, syscall, flag and file.
- **Bold** only for the key number or fact in a paragraph.
- **Bullet lists** for real lists, never to chop a story into fragments.
- **Links:** sources linked inline, and again under **Sources**.

## SEO

- **Title:** about 60 characters or fewer, with the search terms first ("Writing a KVM microVM Runtime in Rust with GPU Passthrough"). Project names nobody searches yet go in the slug and body. The catchy number-led title is for HN and Reddit.
- **Description:** about 140–155 characters, one sentence, with the main numbers.
- **Slug:** short, and never changed after the post is live.
- **Tags:** match the title's terms.

## Privacy

- **No employer or internal names.** Describe a workload generically.
- **`<!-- TODO(briheet) -->` markers** go where only i can fill something in. They show up in the page source.

## Before publishing

- [ ] Does each section have a want, an obstacle and a moment it clicks?
- [ ] Is the output shown before it's explained, and are the wrong guesses still in?
- [ ] Is there at least one honest line about how it felt, and not ten?
- [ ] Does it read out loud like me talking?
- [ ] One flow: no Round/Run/Part/Step labels, no "in part N".
- [ ] First person, no lecturing, no takeaway lists, no slogans or morals.
- [ ] Every number real, with its absolute value and setup.
- [ ] Title ≤ ~60 characters, keywords first; description ~150 characters.
- [ ] No employer names; TODOs filled in or left on purpose.
- [ ] `bun run build` passes.
