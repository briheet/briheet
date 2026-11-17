# Writing style for briheet.com blogs

How I write the long technical posts on this site (kuro, firecracker-nested-restores, golang-optimisations). Use this as the reference when drafting or editing a post, by hand or with an AI. If a draft breaks a rule here, fix the draft.

---

## 1. What a post is

- **A long article you can sit down and read.** It covers one thing I built or debugged, from start to finish, in the order it happened. It is not a changelog, a release note or a summary.
- **Long is fine.** Take the space a topic needs, and don't squeeze ten things into short blocks. If a part only has room to say *that* something happened, it needs more room or should be cut.
- **The reader should be able to build it themselves after reading.** Explain enough of the how (syscalls, ioctls, config options, commands) for someone to follow along.
- **It reads as one flow.** Never split it into "Round 1", "Round 2", "Run A", "Step 3" or "Part 4". Sections follow one another like chapters in a story.

## 2. Voice

- **First person throughout.** Say what *I* did, why, what broke and what I measured. "I put a kprobe on…", "My first guess was memory. It wasn't."
- **Don't lecture the reader.** No "you should", no "always do X", no closing lists of advice. The reader learns from what happened.
- **Casual, like talking to a friend who codes.** Things I actually write:
  - opening with "Hey, how's it going ? Hope you're doing well."
  - lowercase "i" in places (not everywhere), "coz", "btw", "imo", "lol", ":sob:", "yada yada"
  - asides like "Grab a coffee", "Spoiler, yes."
  - admitting mistakes: "I blamed the wrong thing twice here btw."
- **Keep the humour light.** About one aside per section at most, and don't force jokes.
- **Be honest about dead ends.** Keep the wrong guesses, the benchmarks that measured the wrong thing, and the tests that couldn't fail. Those are often the most useful parts.

## 3. Banned: AI-slop patterns

These make a post read as machine-written. Don't use them in headings or in prose.

- **Slogan headings:** "RAM is a file, not just memory", "The cheapest VM is the one you already have", "Count syscalls, not just samples".
- **"X, not Y" or "X is Y, not Z" sentences** used for punch: "Every limit was a wait, not work."
- **One-line morals at the end of a paragraph:** "Measure before you fix.", "An idle device can look dead.", "A check that passes on the old code proves nothing."
- **Takeaway boxes and lists:** "> If you're building your own:", "What i'd do again", "Key takeaways", "Lessons learned", "What I'd do again, in order".
- **Labels that number the post's own pieces:** Round N, Run A, Part 3, Step 2, "post 13", and references like "in part 1" or "we fix it in part 3". Name the thing instead: "the huge pages fix", "the boot profile".
- **Filler openers:** "In this post we will explore…", "Let's dive in", "It's worth noting that".
- **Stacked adjectives and hype:** "blazingly fast", "incredibly powerful", "game-changing".

## 4. Headings

- **Plain and literal.** A heading says what the section is about:
  - "Guest memory as a memfd"
  - "Huge pages with hugetlbfs"
  - "The systemd console timeout"
  - "Passing the GPU through with VFIO"
  - "The nvidia-smi segfault"
  - "Clearing VRAM between tenants"
  - "The foreign-key lock pileup"
  - "Resetting VMs instead of destroying them"
- **Headings with numbers are fine when the number is the topic:** "28 seconds, and counting VM exits", "GPU jobs: 2.1 to 26.9 a second".
- **Use `#` for big chapters only,** and `##` / `###` inside them.
- **Usual opening chapters:** Intro → Why I built it / Leadup → What I used → the theory ("How KVM runs a VM") → The overall design (a mermaid diagram is good here).
- **Usual closing chapters:** What the numbers say (short, factual) → The numbers (one summary table) → End notes → Sources.

## 5. How each topic flows

Inside a section, go in roughly this order, without labelling the steps:

1. **Why I needed it.** What was missing, or what was slow.
2. **How it works underneath**, in plain words. Explain the theory as it comes up: what a VM exit is, why a read lock still writes a cache line, what a MultiXact is. A reader who already knows can skip it.
3. **What I built.** Name the real calls and config: `KVM_SET_USER_MEMORY_REGION`, `memfd_create` + `F_ADD_SEALS`, `VFIO_IOMMU_MAP_DMA`, `driver_override`, `synchronous_commit = off`, `MPOL_PREFERRED`. Short snippets only when they help, and only with real APIs. Never invent code.
4. **What broke.** Show the actual error or log output in a code block *before* explaining it.
5. **What I measured.** A before/after table with absolute numbers.

## 6. Numbers and evidence

This is the core of the low-level posts.

- **Every claim is measured, shown, sourced, or clearly my opinion.** Never invent a number. If I didn't measure it, say so, or leave it out.
- **Give absolute values next to ratios.** "440 → 732 jobs a second", not just "1.7× faster". "p95 15 ms → 23 s".
- **State the setup:** the hardware (`g4dn.metal`, 8× T4, 96 cores; M-series Mac with nested virt), versions (kernel 6.18), build type (release), how many runs and the spread (ranges like "176–182 MiB/s").
- **Tables beat prose for comparisons.**
  - Label columns by what changed: "Before / After", "Fresh VM / Reused", "virtio-mmio / virtio-pci".
  - Never label columns by run letters.
  - Bold the number that matters.
- **Show the raw output:** console lines, `perf` symbols, `pg_stat_statements` rows, `strace -c` counts, dmesg errors.
- **Say how I found it:** `perf stat -e 'kvm:*'`, `top -H`, `strace -c`, kprobes, `udevadm monitor`, live `pg_stat_activity`. The method helps the reader as much as the fix does.
- **Keep the caveats:** "I read that in KVM's source rather than proved it with a test." "Job times have whole-second resolution."
- **Before publishing, run Brendan Gregg's benchmarking checklist on each table:**
  - Why not double?
  - Was it tuned?
  - Did it break limits?
  - Did it error?
  - Does it reproduce?
  - Does it matter?
  - Did it even happen?

## 7. Formatting

- Markdown with frontmatter: `title`, `date`, `slug`, `description`, `categories: [blogs]`, `tags`.
- Code blocks for logs, commands and config, and inline code for every symbol, syscall, flag, file and option.
- Use **bold** sparingly, for the key number or the key fact in a paragraph.
- Use bullet lists for real lists: options, constraints, the parts of a system. Don't use them to chop a narrative into fragments.
- Keep `\` line breaks and small quirks (a space before "?") where they're natural. They're part of the voice.
- Link sources inline (issues, patches, docs) and collect them again in **Sources** at the end.

## 8. SEO

- **Title:** about 60 characters or fewer, with the search terms first: "Writing a KVM microVM Runtime in Rust with GPU Passthrough". The site adds " | Briheet Singh Yadav" after it.
  - Project names nobody searches for yet (like "kuro") go in the slug, description and body, not at the front of the title.
  - A catchier, number-led title can be used when posting to HN or Reddit.
- **Description:** about 140–155 characters, one sentence, with the main numbers: "How I built kuro, a KVM microVM runtime in Rust: 1.7 s boots, T4 GPU passthrough with VFIO, 1,093 VMs on one host, and 1,586 jobs a second."
- **Slug:** short. Don't change it after the post is live.
- **Tags:** match the terms in the title (Rust, KVM, Virtualization, GPU, VFIO, microVM, Nix).

## 9. Privacy and scope

- No employer names, internal product names or internal repo names. Describe a workload generically: "an agent product's workload".
- Leave `<!-- TODO(briheet) -->` markers where only I can fill something in, like the motivation or a repo link. They show up in the page source, so fill them in before sharing widely.

## 10. Checklist before publishing

- [ ] Reads as one flow, with no Round/Run/Part/Step labels and no "in part N" references
- [ ] First person throughout, with no "you should" and no takeaway lists
- [ ] No slogan headings, no "X, not Y" punchlines, no one-line morals
- [ ] Every number is real, with its absolute value and setup; dead ends kept
- [ ] Theory explained where it's first needed
- [ ] Real API names only, no invented code
- [ ] Title ≤ ~60 characters with keywords first; description ~150 characters
- [ ] No employer or internal names; TODOs filled in or left on purpose
- [ ] `bun run build` passes
