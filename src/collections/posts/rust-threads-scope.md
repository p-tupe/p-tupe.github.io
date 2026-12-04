---
date: Fri Dec  4 16:55:57 EST 2026
title: The scope of multi-threading processes in Rust
---

## Intro

Aight, so if you went through my previous post on [serving a simple website in Rust](/rust-spa-tutorial), you already know I'm working on a site to showcase all the items I'm going to offload in a sort of "garage-sale". If you hadn't, well, now you know.

Whilst pulling images for the stuff from my phone, I realized each is a jpg behemoth - several MBs in size. And there's no need for that resolution, I'm not going to print up a billboard of my stuff am I? So I went on to seeing how I could decrease the size in a more "web-palatable" form. And that led me to... webp. Heh. I looked through some CLI programs (didn't even look up quick-convert sites), and somehow ended up on a Rust crate [webp](https://github.com/jaredforth/webp).

I noticed there's a nice and easy example already in [convert.rs](https://github.com/jaredforth/webp/blob/main/examples/convert.rs). _Yoink_

I'm not going to go over the setup and all, look up my previous blogs on how-to. Here, the starting point is the exact example in the file above, written like so:

```rust
fn main() {
    // code to get list of images from args
    convert(/* image path */);
}

fn convert(path: &str) {
    let img = image::open(path).unwrap();
    // ... the rest
}
```

It worked fine, but it took in one image at a time for conversion. But I have _a lot_ of stuff. And so we come to the meat of this post: convert all images in parallel (as much as we can). Enter: **[multi-threading](https://doc.rust-lang.org/book/ch16-01-threads.html)**!

## Multi-threading... yumm!

Conversion is a CPU-bound activity, i.e. it can only go so fast on a machine. You cannot optimize it like IO-bound tasks like sending a network request or such. What it means for this case is that, you can only have as many images converting in parallel as the number of threads your system supports. Thus, spawning a huge number of threads to interleave them or running things in a async runtime like tokio is not going to help things. What we want is as many threads as are supported, but no more. And each thread works through the conversion and then picks the next available image in sync with others. Simple? Heh, let's get to it then.

> In sync = without multiple thread picking the same image, or any skips.

First order of business: how many threads can the system support? Easy, check out [Rust's available_parallelism fn](https://doc.rust-lang.org/stable/std/thread/fn.available_parallelism.html).

So to build up our maxed out thread-pool, we just do:

```rust
for _ in 0..thread::available_parallelism().unwrap().get() {
    // spawning ze threads
}
```

That's all fine and dandy, you say, but how do we make the threads pull next image in queue? Well, with a loop-de-loop _inside_ the thread that's how:

```rust
thread::spawn(|| {
    // pull next image in a loop somehow
});
```

Right, but _HOW_? ... Patience, young Padawan. Let me introduce you to... **drumroll**... [the atomic types](https://doc.rust-lang.org/std/sync/atomic/type.AtomicUsize.html)!!

I'm also gonna pull in another rabbit from the hat (because the title demands it): [a thread scope](https://doc.rust-lang.org/stable/std/thread/fn.scope.html). This will ensure we don't have to worry about joining and syncing and waiting and all those shenanigans.

Right, let's put our Frankenstein back together again... Uh, you get the idea.

```rust
let args = env::args().collect::<Vec<_>>();
let idx = atomic::AtomicUsize::new(1);

scope(|s| {
    use atomic::Ordering::Relaxed as R;
    for _ in 0..available_parallelism().unwrap().get() {
        s.spawn(|| {
            while let Some(img) = args.get(idx.update(R, R, |x| x + 1)) {
                convert(img);
            }
        });
    }
});
```

Huh. Sorry for dumping all of it like that. Let's go over it one at a time.

First, we collect all the image paths with

```rust
let args = env::args().collect::<Vec<_>>();
```

so something like `*.jpg` in current directly will select all the images there in args.

Next, we use index to the above collection with

```rust
let idx = atomic::AtomicUsize::new(1);
```

It's just a fancy `let idx = 1;` with some cross-thread access protections. Read the docs, they'll explain it way better. Next:

```rust
scope(|s| {
    for _ in 0..available_parallelism().unwrap().get() {
        // ...
    }
});
```

We've seen this before; `thread::scope` so we don't worry about cleanup, and the loop to fill up our CPU with some love to the brim.

Finally,

```rust
use atomic::Ordering::Relaxed as R;
s.spawn(|| { while let Some(img) = args.get(idx.update(R, R, |x| x + 1)) { /*..*/ } });
```

is how we get to the index safely (and update it in the same breath); it returns the old value though, parce que we start with 1 and not 0. `args[0]` is the binary executable path, so we skip it.

> All the code is in this [github url](https://github.com/p-tupe/dotfiles/blob/main/scripts/.local/bin/img2webp) for reference.

And that's basically all of it to be honest. Super simple.

Let's recap:

1. Queue all tasks and delegate access using atomic index
2. Optionally, scope threads for easy data access and no manual cleanup
3. Spawn max supported threads inside the scope
4. Loop through tasks inside the thread until the end

And you're done!

> Also take a look at [rayon](https://docs.rs/rayon/latest/rayon/) while you're on the topic.

Either way, have a good day and happy hacking!
