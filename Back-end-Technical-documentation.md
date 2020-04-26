 ![Elixir's logo](https://i.pinimg.com/originals/0c/39/b8/0c39b8be6d2178cbceb5e7b5818b1adc.png)

 # Elixir and OTP:

Elixir is a functional programming language built on the Erlang VM and inspired from Ruby's syntax. OTP(Open Telecom Platform) is a process oriented programming framework integral to Erlang and Elixir. Known for running low-latency, distributed and fault-tolerant systems elixir is one of the languages that took advantages of functionnal and process oriented programming. Each of those paradigms where totally new to us so we thought that our skill improvement would take a exponential path.

 ELixir's ecosystem comes with a set of very useful tools that eases development:
 - Mix (Helps build, compile test and install dependencies)
 - ExUnit (Testing framework) 
 - IEx (Interactive shell of the erlang VM)
 - Hex (Packet manager for Erlang and Elixir)

 Also Elixir is built in a way that each of the processes are lightweight and grows dynamically depending on the charge they need to process, so the memory footprint is very low. These processes are asynchornous, each of them handles a task and only one, sends back a response and then terminate and therefore prevents errors to impact queued requests. The ability to communicate between processes are built in and central to the language system.

 This new way of thinking implicates that learning should not begin with language syntax or “Hello World” examples, but with systems engineering thinking and a design focus on process allocation and this was very difficult to understand on a first hand, producing the code of this project and understanding all of the concepts behind was not easy at all. The time given to achieve such tasks was not enough to dive in every one of these.

 Thanks to elixir's community we had a lot of help to rely on and people on the forum were really nice and reactive. A huge thanks for them.

 Now let's dive into Phoenix framework

-----
![Phoenix framework's logo](https://raw.githubusercontent.com/phoenixframework/phoenix/master/priv/static/phoenix.png)
# Phoenix Framework

Phoenix is a must when diving into web app's with Elixirlang. It eases the development process with its full featured CLI compared to previous framework that we used this was our new Symfony.

Phoenix allows you to manage a huge number of parallel requests which is perfect for creating high capacity APIs. It can handle nearly 2 million request asynchronously for one single application instance. This is also possible thanks to CowBoy, the HTTP server integrated, developed in Erlang which works as if each incoming request had its own dedicated HTTP mini-server. 

Those advantages were crucial for the design of our application as scalability was a primary goal.

