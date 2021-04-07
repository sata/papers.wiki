Grouping links of interests for now. Scattered across my org-roam files too. But these are the ones I find interesting enough to keep here.

# Linux kernel
## io_uring
* https://thenewstack.io/how-io_uring-and-ebpf-will-revolutionize-programming-in-linux/
* https://lwn.net/Articles/810414/
* :eyes: https://developers.mattermost.com/blog/hands-on-iouring-go/
* :eyes: https://kernel.dk/io_uring.pdf

# Go

* [dgryski/go-perfbook](https://github.com/dgryski/go-perfbook)
* :eyes: [Gotchas in the Go Network Packages Defaults](https://lobste.rs/s/chfmrw/gotchas_go_network_packages_defaults)
* :eyes: [Block Profiling in Go](https://github.com/DataDog/go-profiler-notes/blob/main/block.md)
* [go-systemd](https://github.com/coreos/go-systemd/tree/master/examples/activation/httpserver)
## Concurrency
### Basics
* https://golang.org/doc/effective_go#concurrency
* https://golang.org/doc/effective_go#channels

### Reflections
* https://gobyexample.com/non-blocking-channel-operations
* https://go101.org/article/channel-closing.html
* https://github.com/ipfs/go-ipfs/issues/5810
* https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/
* https://rakyll.org/leakingctx/
* https://dave.cheney.net/practical-go/presentations/qcon-china.html#_never_start_a_goroutine_without_knowning_when_it_will_stop

The fact that it's mentioned in [MutexOrChannel](https://github.com/golang/go/wiki/MutexOrChannel) that it's better to sync state over mutex, hints at what limitations channels have. 

The inability to non-destructively observe if a channel is closed or not is an inconvenience but not a deal-breaker as you can have a signal channel in the opposite direction for long-running goroutine to indicate that it's stopped processing requests.

```
select {
	case <-u.stopped:
		return nil, StoppedErr
	default:
	}
```

Giving you the ability to the following.

The same use of select statement with timers can mimic request sending as in Erlang with timeouts:

```
	select {
	case <-time.After(reqTimeout):
		return nil, TimedoutErr
	case u.requests <- r:
	}
```

However, if you do this your code suddenly becomes very verbose, particularly if you have a response channel to let the other goroutine respond on.

This feels very primitive and unorganised in comparison with Erlang, particularly when comparing `gen_servers` and `supervisors`. The lack of linking processes and mailboxes makes it however hard to translate those concepts into clean code. It's possible, and I should investigate [suture](https://github.com/thejerf/suture/) more. However, the discussion on [go-ipfs](https://github.com/ipfs/go-ipfs/issues/5810) resonates well. I'm considering to draw the conclusion that, if you have a long-running service with the state and you need to manage concurrency over channels, you probably want to break it out into its own service, or rewrite it. If it's many readers and one writer, mutex will work fine.

Coming from Erlang mindset, this feels very unnatural and dirty. Mutexes are not as robust and easy to handle as messages with the structure of OTP. Timeouts are good for reliability and the ability to crash and recover from a clean state without polluting your business logic with recovery code. 

How do you timeout access to a mutex wrapped map? You don't, you just have to be careful with locks and rely heavily on defers. 

Using context Cancel functions for shutdown/cleanup works fairly well. 

```
for {
	select {
	case <-ctx.Done():
        ...
	default:
		select {
		case r := <- another_channel:
                ...
		}
	}
```

Can be used to establish one channel's priority over another. As case statements do not infer any priority order, now would have to do the above to prioritise if two channels had events _very close_ to each other and you want to process one over the other.

Another indication where channels are simply too primitive for what I would like to use them for. If a concept of actors like Erlang existed, where every actor had it's own mailbox (i.e channel), it would make sense then to provide priority handlers to the mailbox, just like the order of gen_server handlers are evaluated in order. 

# Documentation of Architecture
* [Rust analyzer example](https://github.com/rust-analyzer/rust-analyzer/blob/d7c99931d05e3723d878bea5dc26766791fa4e69/docs/dev/architecture.md)
  * [Nygard's ADR](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) is a good way of tracking _change_ however, rust-analyzer architecture document is a good example of maintaing a architecture _view_ of a system

# Communication
* [Pair Programming with Snakes](https://sonnet.io/posts/snakes/)

# Reading recommendations
* https://huth.me/blog/my-staff-software-engineering-reading-list/