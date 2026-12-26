# #Go

- 2024.07

## Преимущества Golang, 2026

- :sparkles: Подходит для разработки и деплоя на маломощном железе. Выжимает из железа максимум
- :sparkles: Сверхбыстрая компиляция
	- Приятная разработка, быстрый деплой
- :sparkles: Экономия оперативы - потребляет десятки мегабайт вместо сотен, как у NodeJS / PHP / Ruby / Java
	- Актуально в связи с техническим упиранием в плотность транзисторов, экономическим кризисом и кризисом на оперативу 2026-го
- :sparkles: Сборщик мусора - редкость для компилируемого языка, ориентированного на максимальную производительность
- :sparkles: Самый быстрый в рантайме "из коробки" для разработки web-серверов
- :sparkles: Хорошая стандартная библиотека
- :sparkles: Поощряет писать простой понятный код
- :sparkles: Кросс-компиляция на любую платформу с любой платформы
- :microbe: Нужна система 2010+ для запуска/компиляции программ на Golang
- :microbe: Популярность уже почти не растёт
- :microbe: Не самое дружелюбное к новичкам коммьюнити
- :microbe: Меньше библиотек и готовых проектов. И те, что есть, менее популярны и более сырые.
- :microbe: В основном деплой и web-разработка.
- :microbe: Есть TinyGo для embedded-устройств, но он ограничен (однопоточный)
- :microbe: Простые struct и interface могут не подходить для описания сложной бизнес-логики
- :microbe: Для надёжности и корректности кода не хватает Immutable-структур данных
- :microbe: Компилятор мало помогает с ошибками бизнес-логики и корректности кода, на каждый проект приходится искать, дорабатывать и навешивать свои кастомные линтеры.

## :deciduous_tree: Go projects

### :scroll: project #list

- [awesome-go](https://github.com/avelino/awesome-go) by [avelino](https://github.com/avelino)
	- _A curated list of awesome Go frameworks, libraries and software_

- [Trending Go repositories on GitHub this month](https://github.com/trending/go?since=monthly)

- [Go repos: most popular](https://github.com/search?q=language%3AGo&type=repositories&s=stars&o=desc)

### CLI tools

- [fzf: :cherry\_blossom](https://github.com/junegunn/fzf) by [junegunn](https://github.com/junegunn)
	- _A command-line fuzzy finder_

- [lazygit](https://github.com/jesseduffield/lazygit) by [jesseduffield](https://github.com/jesseduffield)
	- _simple terminal UI for git commands_

- [commitizen-go](https://github.com/lintingzhen/commitizen-go) by [lintingzhen](https://github.com/lintingzhen)
		- _The commitizen command line utility, without nodejs._

### embedded

- [gokrazy](https://github.com/gokrazy/gokrazy) by [gokrazy](https://github.com/gokrazy)
	- _turn your Go program(s) into an appliance running on the Raspberry Pi 3, Pi 4, Pi 5, Pi Zero 2 W, or amd64 PCs!_
	- :tv: [Zürich Go Meetup: Run Go programs on your Raspberry Pi with gokrazy! | YT](https://www.youtube.com/watch?v=mv_THRgLRHY)

### #JS tooling

- [esbuild](https://github.com/evanw/esbuild) by [evanw](https://github.com/evanw)
	- _An extremely fast bundler for the web_

### #LAN

- [gogs](https://github.com/gogs/gogs) by [gogs](https://github.com/gogs)
	- _Gogs is a painless self-hosted Git service_

### Online #service

- [freehire](https://github.com/strelov1/freehire) by [strelov1](https://github.com/strelov1)
	- _freehire | the open-source search engine for job seekers_

### #admin

- [rclone](https://github.com/rclone/rclone) by [rclone](https://github.com/rclone)
	- _"rsync for cloud storage" - Google Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Wasabi, Google Cloud Storage, Azure Blob, Azure Files, Yandex Files_

## :jigsaw: Go #lib<span>&hairsp;s</span>

- helpers
	- [goutil: 💪 Helper Utils(700+)](https://github.com/gookit/goutil) by [gookit](https://github.com/gookit)
		- _int, byte, string, array/slice, map, struct, dump, convert/format, error, web/http, cli/flag, OS/ENV, filesystem, system, test/assert, time and more. Go 常用的一些工具函数：数字，字符串，数组，Map，结构体，反射，文本，文件，错误，时间日期，特殊处理，格式化，常用信息获取等等_

- `+` lua
	- [gopher-lua: GopherLua](https://github.com/yuin/gopher-lua) by [yuin](https://github.com/yuin)
		- _VM and compiler for Lua in Go_

- #FP
	- [fp-go](https://github.com/IBM/fp-go) by [IBM](https://github.com/IBM)
		- _functional programming library for golang_

- TDD
	- [goblin](https://github.com/franela/goblin) by [franela](https://github.com/franela)
		- _Minimal and Beautiful Go testing framework_
- gui
	- https://github.com/andlabs/ui - 2300+ commits

## :sparkles: Go features

- [Go features by version](https://antonz.org/which-go/)
	- 1.18 / Mar 2022
		- Generic programming using type parameters.

- _Golang was designed to solve several problems, including **slow build time**, uncontrolled dependencies, effort duplication, difficulty writing automatic tools and cross-language development._

- [Go Developer Survey 2023 H2 Results - The Go Programming Language](https://go.dev/blog/survey2023-h2-results)
	- AI/ML adoption is yet low
	- devs wish more clear errors explanation
	- work more on microservices then monolithic apps. A majority of respondents build microservices in a polyglot of languages, with only about ¼ exclusively using Go.
	- What used for?
		- API/RPC services (non-HTML): 74%
		- CLI: 62%
		- libs: 44%
		- websites/HTML services: 42%
		- #systemScripting: 38%
		- Data processing: 37%
		- Daemons (moniroring): 34%
		- Desktop/GUI apps: 9%
		- Embedded: 7%
		- AI/ML: 4%
		- Games: 4%
		- Mobile apps: 3%

- [ ] :beginner: [Channel Axioms | Dave Cheney](https://dave.cheney.net/2014/03/19/channel-axioms)

- :tv: [THIS Is Why You Should Learn Golang (as a Software Engineer) | Melkey | YT](https://www.youtube.com/watch?v=OCotIc2Ah_0)
	- Ken Thompson is Go developer too
	- 5x more jobs then Rust
	- golang rep has more stars than TS & Rust langs
	- One of the best standart libraries
	- Comments: guy solves Advent of Code with Go

- :tv: [Should you learn Go in 2023? | Dreams of Code | YT](https://www.youtube.com/watch?v=U2PpMZ7hWpg)
	- Robert Griesemer worked at Golang. Before that on V8 engine
	- (basic channels examples)
	- robust standart library

### #systemScripting

- :tv: [We can now write scripts using these languages, but is it worth it? | Dreams of Code | YT](https://www.youtube.com/watch?v=eRHlFkomZJg)
	- good & extensive standart library
	- [scriptisto](https://github.com/igor-petruk/scriptisto) by [igor-petruk](https://github.com/igor-petruk)
		- _A language-agnostic "shebang interpreter" that enables you to write scripts in compiled languages._
		- but written in #Rust

- errors can be easily ignored (no need for `try ... catch` blocks)

### code organisation

- http://stackoverflow.com/questions/9985559/organizing-a-multiple-file-go-project
- http://golang.org/doc/code.html

### polymorphism

- http://golangtutorials.blogspot.ru/2011/06/polymorphism-in-go.html

### debugging

- [delve](https://github.com/go-delve/delve) by [go-delve](https://github.com/go-delve)
	- _Delve is a debugger for the Go programming language._
- :tv: [Deterministic debugging with Delve And the state of Delve | YT](https://www.youtube.com/watch?v=sMnw28M-fMg)

- [ ] :tv: [Start using this Go design pattern.. Consumer Interfaces! | YT](https://www.youtube.com/watch?v=HtMPLiyC8W4&t=4s)

### #WASM

- :speech_balloon: [Running Go in the browser. TinyGo + Wasm + WebGL | /r/golang](https://www.reddit.com/r/golang/comments/1acjtc5/running_go_in_the_browser_tinygo_wasm_webgl/)
- :beginner: [Creating WebGL apps with Go | Gopher Academy Blog](https://blog.gopheracademy.com/advent-2018/go-webgl/)
	- [Whisper Simulation](https://divan.dev/whispervis/)
	- :heavy 8.6 mb `whispervis.js`

## :beginner: Go guides

- [The Zen of Go](https://the-zen-of-go.netlify.app/)

## :arrow_up::arrow_down: Go #WebDev

- [hugo](https://github.com/gohugoio/hugo) by [gohugoio](https://github.com/gohugoio)
	- _The world’s fastest framework for building websites._

- Templ

- :tv: [Golang + Templ Tutorial ( The Basics of go Templ ) #1 | YT](https://www.youtube.com/watch?v=0ZGZyxqa9Og)

- [ ] :tv: [Why We Switched From Svelte Kit To Golang + HTMX | Anthony GG | YT](https://www.youtube.com/watch?v=zB9tEQYLPL4)
	- +Templ
	- Had Svelte Kit SSR, business logic on Go, duplicated Go types in Typescript

- [ ] :tv: [The HATE Stack - Simple and Efficient | YT](https://www.youtube.com/watch?v=bti-bnGbyak)
	- HtmlX
	- Alpine - [Alpine.js](https://alpinejs.dev/)
	- Turso - SQLite
	- Echo - Go web framework

- [ ] #ORM
	- [ ] gorm

- [ ] :tv: [The Truth About HTMX & Golang | YT](https://www.youtube.com/watch?v=MeTj4i4FmVs)

- web framework
	- http://beego.me/
	- json responce
		- http://beego.me/docs/mvc/controller/jsonxml.md

## :toolbox: Go #tool<span>&hairsp;s</span>

- IDE
	- liteide
		- "LiteIDE is fantastic for Debugging."
		- https://code.google.com/p/golangide/
		- http://sourceforge.net/projects/liteide/
- tools
	- http://gvmtool.net/
- version manager
	- https://github.com/moovweb/gvm
- packages version managers
	- https://code.google.com/p/go-wiki/wiki/PackageManagementTools
	- https://github.com/mattn/gom
	- https://github.com/tools/godep

- use C preprocessor
	- http://nirbhay.in/2013/06/preprocessing-go-programs/

## Go #vs

- vs #Rust
	- :horse_racing: [Rust vs Go: Programming Language Duel | YT](https://www.youtube.com/shorts/R19xo9aQ164)
	- [startup-time](https://github.com/bdrung/startup-time) by [bdrung](https://github.com/bdrung)
		- _Measure startup time of different programming languages_
		- 20% faster the #Rust?

		- [1m-go-websockets](https://github.com/eranyanay/1m-go-websockets) by [eranyanay](https://github.com/eranyanay)
			- _handling 1M websockets connections in Go_

- vs #NodeJS
	- :newspaper: [Node vs Go: API Showdown | dev.to](https://dev.to/ocodista/node-vs-go-api-showdown-4njl)
	- :newspaper: [Переходим с Node.js на Go… но это не точно | mkant | Хабр](https://habr.com/ru/articles/890882/)
		- Прикладные API-сервера, для которых чаще всего используют Ноду устроены таким образом, что получить выигрыш производительности переходом на Go довольно трудно, а вот замедлить разработку очень легко.
		- BFF - В этой схеме основную нагрузку несёт система управления базой данных (СУБД). Скорость приёма запросов незначительно влияет на результат и зависит от архитектуры веб сервера
		- Node: код короче, dev-режим запуска, максимально удобная работа с JSON, не нужно "прокидывать" ошибки по всей цепочке функций
		- Golang: бинарный Protobuf удобнее

- vs #Java
	- :tv: [Pros & Cons of Golang (as a Java programmer) | Golang Dojo | YT](https://www.youtube.com/watch?v=mFKwF7m3GuM)

## :microbe: Go disadvantages

- :tv: [HARD truths before switching to Go... | Awesome | YT](https://www.youtube.com/watch?v=UEU4SzBjqrc), 2025
	- repetititve structure envelope
	- repertitive error values handling
	- no function overload

- :tv: [Golang Is Not a Sexy Programming Language | YT](https://www.youtube.com/watch?v=eQbc7cUrKzA)

- :newspaper: [We Need To Talk About The Bad Sides of Go | by Aviv Carmi | Oct, 2022 | Medium](https://web.archive.org/web/20221018104216/https://medium.com/@avivcarmis/we-need-to-talk-about-the-bad-sides-of-go-568a1e5adbc6)
	- :microbe: Symbols starting with an uppercase letter are automatically public and the rest are private. In most other languages, type names, by convention, begin with an uppercase letter, and variable names begin with a lowercase one. This convention means that variables can never shadow types.
	- advices Golang sentinel errors
	- [comments on Reddit | r/programming](https://www.reddit.com/r/programming/comments/ykz7rq/we_need_to_talk_about_the_bad_sides_of_go/)
		- :microbe: _Google has a toxic relationship with the open source community. Google spent YEARS just closing pull requests, discussions, and ideas about generics in Golang. They just change their mind on a whim and refuse to invite discussions simply because something doesn't fit their exact individual decision despite community support._

- http://www.quora.com/Do-you-feel-that-golang-is-ugly/answer/Tikhon-Jelvis
- http://lambda-the-ultimate.org/node/4554
- http://www.quora.com/What-reasons-are-there-to-not-use-Go-programming-language?redirected_qid=1787465

## Why is Go's Garbage Collection so criticized? : r/golang

- https://www.reddit.com/r/golang/comments/z1o2oe/why_is_gos_garbage_collection_so_criticized/?rdt=56407

Takn0711:

_IMHO it's because of the weird place Go is in._

_If you have a low level language, such as C/C++, you want to control everything that's happening, and avoid the overhead of carbage collection: since you are in control of everything, you are supposed to know when to free memory, no need for someone else to scan your memory._

_If you have a high level language, like Python, JS, and Java to a certain extend (I do consider Java as medium-high level), you already have performance overhead by definition, because of the VM/interpreter, so you don't mind having a bit more to delegate the memory handling to someone else and make your code simpler._

## Downsides of Go | /r/golang, 2024

https://www.reddit.com/r/golang/comments/1dxax0m/downsides_of_go/

zer00eyz:
- You have to throw away a lot of muscle memory from other languages. It's pretty easy to move from JS/Ruby/Python ... Go is a shift to how you think and work. Strong standard lib, resist the urge to "grab a package for that" and so on...
- There are some funky edge cases: closed channels is a great example here.
- C integration leaves something to be desired. It works, and works well, but there are dragons there that can bite you in the ass. Escaping to C isn't an easy magic bullet Ala python.
- Plugins are abject misery. The hashicorp lib does a lot to make this livable but it isn't "real" plugins. If you need a pluggable system look elsewhere (or use hashis' api hack)

reflect25:
* It’s not null-safe (in the sense that it does have null values)
* Nils, even if you code is safe from them, somebody else's on the project might not be and it just sucks
Just to explain a bit; it is moderately mitigated with golang's ability for multiple return values and the common pattern of returning (result, err) as well as checking if the err is nil.

Handsomefoxhf: My complaints usually are:
Nils, even if you code is safe from them, somebody else's on the project might not be and it just sucks;
Zero-values instead of defaults, JSON encoding nil-slices as nil, not empty slice;
Lack of standard library components like a generic syncmap, some slice and string operations;
No generic methods on structs, only generic structs.

zirouk: nils are one of Go’s worst features. I don’t think people truly appreciate the cost of not being able to guarantee something isn’t nil. Who on earth wants to handle nils at every layer of their application? Give me a proper algebraic type system any day.

- Handsomefoxhf: For me an even bigger issue is that I see different workarounds for this every time and they're all kind of stupid, I've seen those:
	- Passing everything as values. Works well until you're copying 800-byte structures or passing slices, as they're still "passed by reference"
	- Using some obscure library to represent nil's in structs (null.String) and such.
	- Straight up not checking anything:)

p_bzn:
- Weak abstraction power which limits the expressiveness of the language resulting in “idiomatic reinvent the wheel” all over the place.
- Implicit interfaces and mutations. There is no way to see whether anything method implements an interface or not in a simple declarative way. You don’t know whether reference type is gets mutated / cloned in the method / function.
- Imperative paradigm with no OOP nor FP resulting in awkward software design at scale. Complete lack of FP paradigm makes data processing cumbersome with no alternative.
- Weak type system by design. Generics as an afterthought.
- Error identification at handling stage. Code is awkward with Error.Is when you need to know why, for example, SQL driver returned error. Constrain violation? Field limit check fault? Good luck write code to figure that out.

gomsim: I'm probably too new (a month-ish) to Go have any real gripes with it. Most things mentioned here I just roll with and accept.
What really made me consider tearing out my hair for a second was something as silly as the lack of function overloading. Eg: func Publish(message string) func Publish(message string, id int)
Oh, and I also swore loudly when I realized strings are formatted java style with fmt.Sprintf and lots of %s and variables. I greatly prefer the Kotlin and TypeScript style with in-string varable references.

poggioreal: Go takes a minimalist approach, so it doesn’t offer as many data structures as, for example, C++. For this reason, certain specific data structures need to be reimplemented in Go using a combination of Maps, Slices, and Channels.

## Go - самый скучный язык? / Merion Academy / YT, 2026.04

- https://youtube.com/watch?v=r5sS2T2Nx9M

Google поняли, что разработчики тратят часы рабочего времени каждую неделю только на сборку.

2007 - начало разработки. Нужен был надёжный предсказуемый язык, решающий типичные реальные проблемы.

1:10 Лёгкий в изучении, простой для чтения. Компилятор должен работать настолько быстро, чтобы разработчик не успевал отвлечься и сходить за кофе. Простая в использовании многозадачность.

2:10 Отказ от модификаторов доступа, классов, наследования, перегрузки методов, исключений.

3:40 Март 2009.

4:30 Go компилирует не отдельные файлы, а целые пакеты и компилятор помнит, что уже собирал.

5:30 Композиция вместо наследования. Автоматические интерфейсы (утиная типизация).

7:30 Мощная stdlib, особенно пакет для работы с сетью. Тестирование, бенчмарки.

8:30 Профилировщик go pprof - куда уходит память и проц. мощь. Статический анализатор `go vet`. Управление зависимостями go mod. go fmt.

9:20 Горутины. go перед функцией => параллельный запуск. Горутины очень лёгкие, от 2kb оперативы, не как потоки в системе. Можно запускать десятки тысяч.

11:00 Каналы нужны для общения между горутинами. Горутина будет ждать, если канал не готов. Однако горутины будут висеть в памяти, если их неправильно спроектировать.

12:00 Что пишут на Go? Микросервисы. DevOps (docker, kubernetes, Terraform).

12:30 Можно писать быстрые и надёжные утилиты.

13:00 Недостаточно фич. Генерики добавили в 2022.

## Results from the 2025 Go Developer Survey - The Go Programming Language

https://go.dev/blog/survey2025

### What types of things do you build with Go?

- Command-line tools (CLI): 74%
- API/RPC services (returning non-HTML): 73%
- Libraries or frameworks: 49%
- Websites / web services (returning HTML): 46%
- Cloud infrastructure tools: 38%
- Data processing pipelines: 37%
- Monitoring / observability tools: 32%
- Desktop / GUI applications: 12%
- ML/AI models, tools, or agents: 11%
- Games or gaming infrastructure: 7%
- Something else: 4%

### What are the biggest challenges facing Go developers?¶

“There is nothing (in the compiler) that stops me from using a maybe nil pointer, or using a value without checking the err first. That should be [baked into] the type system.” — Somewhat satisfied / < 3 years / Technology

“I like \[Go\] but I didn’t expect it to have nil pointer exceptions :)” — Somewhat satisfied / 3 – 10 years / Financial services

“Many pacakges are just clones/forks or one-off pojects with no history/maintenance. [sic]” — Very satisfied / 10+ years / Financial services

“Being able to filter by criteria like stable version, number of users and last update age at pkg.go.dev could make things a bit easier.” — Very satisfied / < 3 years / Technology

### What are your three most frustrating things about working with Go?

- Ensuring our Go code follows best practices / Go idioms: 33%
- A feature I value from another programming language isn't part of Go: 28%
- Finding trustworthy Go modules and packages: 26%
- Writing code documentation / keeping it up-to-date: 15%
- Keeping my module dependencies up-to-date with security patches: 15%
- Ensuring our Go code is thoroughly tested: 15%
- Optimizing for resource consumption (CPU, memory, etc.): 14%
- Learning how to use Go modules and packages: 12%
- Diagnosing problems in Go code: 11%
- Something else: 10%
- The responsiveness of gopls / VS Code: 10%
- Monitoring our Go services running in production: 10%
- Building AI/agentic systems in Go: 9%
- Ensuring our Go services running in production don't have known security vulnerabilities: 8%
- Optimizing for resource scale (high CPU counts, large memory, etc.): 8%
- Optimizing for latency: 6%
- Missing functionality in gopls / VS Code: 6%
- Problems with the stability / reliability of the services we build with Go: 2%

## #security

- :scroll: [Golang | Products and vulnerabilities, CVEs](https://www.cvedetails.com/vendor/14185/Golang.html)

## #requirements

> :speaking_head_in_silhouette: Почему Go требует ядро Linux 3.2+?,

:robot_face: DeepSeek, 2026:

Go использует системные вызовы и возможности ядра, которые появились или стали стабильными в версии 3.2:

- 1. clock_gettime() с CLOCK_MONOTONIC
   - Используется для точного измерения времени (time.Now(), таймауты)
   - Стабильная реализация с ядра 3.2
- 2. prctl(PR_SET_NAME)
   - Установка имени потока/процесса
   - Нужна для runtime.Gosched(), профилирования
- 3. sched_getaffinity()
   - Получение информации о CPU
   - Используется в runtime.GOMAXPROCS()
- 4. futex() с приватными флагами
   - FUTEX_PRIVATE_FLAG - оптимизация для однопроцессных приложений
   - Критично для горутин и каналов.....

### Pledge и Unveil в OpenBSD

Pledge и Unveil — это уникальные механизмы безопасности OpenBSD, которые позволяют программе добровольно ограничить себя в правах.

Pledge (обещание)

Концепция:

Программа "обещает" ядру использовать только определённые категории системных вызовов. После вызова pledge(), любые другие syscalls будут заблокированы.

### Таблицы минимальных версий ОС для Go

#### Linux

| Версия Go    | Мин. ядро | Год ядра | Известные дистрибутивы          |
| ------------ | --------- | -------- | ------------------------------- |
| Go 1.0-1.3   | 2.6.16+   | 2006     | RHEL 5, Debian 4, Ubuntu 6.06   |
| Go 1.4-1.6   | 2.6.23+   | 2007     | RHEL 5.4, Debian 5, Ubuntu 8.04 |
| Go 1.7-1.9   | 2.6.23+   | 2007     | RHEL 5.4, Debian 5, Ubuntu 8.04 |
| Go 1.10-1.12 | 2.6.23+   | 2007     | RHEL 5.4, Debian 5, Ubuntu 8.04 |
| Go 1.13-1.17 | 2.6.32+   | 2009     | RHEL 6, Debian 6, Ubuntu 10.04  |
| Go 1.18-1.19 | 2.6.32+   | 2009     | RHEL 6, Debian 6, Ubuntu 10.04  |
| Go 1.20      | 3.1+      | 2012     | RHEL 7, Debian 7, Ubuntu 12.04  |
| Go 1.21+     | 3.2+      | 2012     | RHEL 7, Debian 7, Ubuntu 12.04  |

#### Windows

| Версия Go    | Мин. Windows    | Год выхода | Server-версия   |
| ------------ | --------------- | ---------- | --------------- |
| Go 1.0-1.4   | Windows XP SP2+ | 2004       | Server 2003+    |
| Go 1.5-1.9   | Windows Vista+  | 2006       | Server 2008+    |
| Go 1.10-1.19 | Windows 7+      | 2009       | Server 2008 R2+ |
| Go 1.20-1.23 | Windows 8+      | 2012       | Server 2012+    |
| Go 1.24+     | Windows 10+     | 2015       | Server 2016+    |

#### MacOS

| Версия Go | Мин. macOS | Год выхода | Кодовое имя |
|-----------|------------|------------|-------------|
| Go 1.0-1.5 | macOS 10.6+ | 2009 | Snow Leopard |
| Go 1.6-1.12 | macOS 10.8+ | 2012 | Mountain Lion |
| Go 1.13-1.17 | macOS 10.10+ | 2014 | Yosemite |
| Go 1.18-1.19 | macOS 10.13+ | 2017 | High Sierra |
| Go 1.20-1.21 | macOS 10.15+ | 2019 | Catalina |
| Go 1.22+ | macOS 11+ | 2020 | Big Sur |

#### FreeBSD

| Версия Go | Мин. FreeBSD | Год выхода |
|-----------|--------------|------------|
| Go 1.0-1.9 | FreeBSD 8+ | 2009 |
| Go 1.10-1.12 | FreeBSD 10+ | 2014 |
| Go 1.13-1.16 | FreeBSD 11+ | 2016 |
| Go 1.17-1.19 | FreeBSD 12+ | 2018 |
| Go 1.20-1.21 | FreeBSD 12.3+ | 2021 |
| Go 1.22+ | FreeBSD 13+ | 2021 |

#### OpenBSD

| Версия Go | Мин. OpenBSD | Год выхода |
|-----------|--------------|------------|
| Go 1.0-1.3 | OpenBSD 5.2+ | 2012 |
| Go 1.4-1.9 | OpenBSD 5.6+ | 2014 |
| Go 1.10-1.15 | OpenBSD 6.2+ | 2017 |
| Go 1.16-1.19 | OpenBSD 6.8+ | 2020 |
| Go 1.20-1.21 | OpenBSD 7.0+ | 2021 |
| Go 1.22+ | OpenBSD 7.4+ | 2023 |

#### Android

| Версия Go | Мин. Android | API level | Год выхода |
|-----------|--------------|-----------|------------|
| Go 1.5-1.9 | Android 4.1+ | API 16 | 2012 |
| Go 1.10-1.13 | Android 4.4+ | API 19 | 2013 |
| Go 1.14-1.16 | Android 5.0+ | API 21 | 2014 |
| Go 1.17-1.19 | Android 6.0+ | API 23 | 2015 |
| Go 1.20+ | Android 7.0+ | API 24 | 2016 |

#### iOS

| Версия Go    | Мин. iOS | Год выхода |
| ------------ | -------- | ---------- |
| Go 1.5-1.9   | iOS 7+   | 2013       |
| Go 1.10-1.15 | iOS 9+   | 2015       |
| Go 1.16+     | iOS 12+  | 2018       |

## Почему разработчики Go любят обходиться стандартной библиотекой? 2026.09

> 🗣️ Разработчики Go любят обходиться стандартной библиотекой почти в любом случае. Почему?

🤖 DeepSeek:

Создатели Go: "У нас есть всё необходимое"

Роб Пайк: "Меньше - значит больше"
Стандартная библиотека - это часть языка, она:
- Всегда доступна
- Хорошо протестирована
- Стабильна (обратная совместимость гарантирована)
- Не требует зависимостей

Стандартная библиотека обновляется вместе с Go
Ваш код будет работать через 10 лет

Внешние библиотеки могут:
- Быть заброшены автором
- Сменить API
- Иметь баги
- Исчезнуть из репозитория

## Почему все пишут на GO? / AvitoTech / YT shorts, 2025

https://youtube.com/watch?v=JRsrp1-B-5I

Go прост до такого безобразия, что именно эта простота вызывает сложности.

## Golang CPU requirements

🤖 GoogleAI, 2026:

https://go.dev/wiki/MinimumRequirements

Go has very minimal baseline CPU hardware requirements, running on almost any 32-bit or 64-bit processor architecture.

- x86 / AMD64: The default baseline (GOAMD64=v1) requires a standard 64-bit x86 processor. You can target optimization levels up to v4 using environment flags, where v2 adds SSE3/SSE4 and v3 adds AVX2 support.

- x86 (32-bit): Requires at least an SSE2-capable processor by default (GO386=sse2), or a soft-float fallback for older chips.

- ARM: Supports ARMv5 (with software floating point) up to modern ARMv7 and 64-bit ARM (ARM64/AArch64) cores.

## I Tested 8 Programming Languages on a Server / Arjay McCandless / YT, 2026

https://youtube.com/watch?v=sQXFhh_PiG4

9:40 Go
10:10 vs Rust. Postgres became a bottleneck
12:00 SQLite: но network/socket round-trip (library inside application)
12:15 SQLite Write-ahead mode. Doubled users througput compared to PostgreSQL!
13:30 Alternative: Move DB to separate host?

## 🗣️️ Мнение про Golang и переходы между языками программирования / d9k, 2026.11

Обычно из Rust переходят в Golang, чтобы быстро писать прототипы, не продумывая время жизни переменных, архитектуру и т. д.
G
Из Golang переходят в Rust когда хотят, чтобы из коробки их код мог работать со сложными кейсами на все случаи жизни. У обоих языков хорошая стандартная библиотека, но corner-case'ы Rust из коробки лучше обрабатывает.

Философия Golang - простота и скорость компиляции. И горутины с каналами - самые быстрые примитивы для параллельного программирования под нагрузками.

Философия Rust - избыточность, продуманность и полная поддержка низкоуровневого программирования.

## 🗣️️ Мнение про то, что стоит разрабатывать на Golang

...консольные утилиты тоже, Docker на Golang.

не подходит для тяжёлых вычислений (компилятор быстрый за счёт простоты, поэтому не применяет многие оптимизации) и realtime (из-за сборщика мусора, хоть сборщик мусора самый быстрый из всех языков со сборщиком мусора)

вообще не подходит для написания драйверов, ядра операционных систем, вирусов, то есть что-то совсем низкоуровневое

## 🗣️️ Мнение про Golang в #AI

Я новичок, но хочу сказать, что Golang офигенен для работы с ИИ, т. к. очень быстрая компиляция.

Т. е. ИИ быстро ошибся - быстро поправил.