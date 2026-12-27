Physics and economics go a long way toward explaining why I build forecasting
and risk models for financial markets. The part where I started writing my
own CUDA kernels is a little harder to blame on either department.

My private research and trading platform started in Python and grew into
a distributed C++ system, now on its seventh version. A hidden Markov model
helps me spot shifts in market regimes, and I check investment theses
against a causal graph for contradictions. To see how a model holds up over
time, I test it on successive stretches of market data it hasn’t seen. The
finalists get one shot at the last stretch. Even the scoring system has to
earn my trust by distinguishing a signal I’ve planted in synthetic data
from pure noise.

Keeping my projects moving became a project of its own. I’m building
[<img src="https://raw.githubusercontent.com/yureisha-io/.github/8ff9f64521df4dfc0db0735413d64dfe80ab0722/profile/assets/ghost-flame.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Yureisha](https://github.com/yureisha-io)
as an automated software factory for any kind of project or target system.
It assigns work from the backlog to coding agents, runs the tests, and
sends changes back for another pass if a test fails. It also coordinates
the community around the code, routing contributors’ pull requests for
review and flagging issues and discussions that need a reply. I run it
all from a Mac app I’m writing in Swift.

With
[<img src="https://raw.githubusercontent.com/craneq-io/.github/b03e63e500b7f7aff94508a638f87316db01a1dd/profile/assets/crane-animated.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;CraneQ](https://github.com/craneq-io/engine),
I translate federal tax rules into Lean, where I have to spell out the
difference between “this rule doesn’t apply” and “we’re missing a fact.”

As for those CUDA kernels, I like following a calculation all the way down
to the hardware. That same curiosity about what’s running where is behind
[<img src="https://raw.githubusercontent.com/k3sm-io/k3sm/dcab6e17538eaafbfb974e42ed8cb59e13af3607/brand/k3sm-mark-flutter.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;k3sm](https://github.com/k3sm-io/k3sm),
my Kubernetes distribution for Apple Silicon. Its native pods run as
sandboxed macOS processes, so you can [find the same workload](https://k3sm.io/)
with both `kubectl` and `pgrep`.

For the perennial question “Where did I read that?” there’s
[<img src="https://raw.githubusercontent.com/kitsumiko/papers/9397e9f62ad9366d977d18a3586ee2fe9966c48d/brand/open-book.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;papers](https://github.com/kitsumiko/papers),
my personal reading log. I’ve organized it into
[reading paths](https://github.com/kitsumiko/papers/blob/main/learning-path.md)
so you can follow along.

You can still find me as **miko** on [SWmud](https://swmud.org/).
Some of us never left.
