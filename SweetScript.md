This is our neat little scripting language. It's a lisp, so it might seem a little alien to some of you, but it's actually a really simple and fun language.

A very basic example script would look like this:

```scheme
(let update 
	(fn()
		(print "update" newline)))

(let instantiate
	(fn()
		(print "instantiate\n")))

(let fixedUpdate
	(fn()
		(println "fixed update")))
```

You can override basic functions like update, instantiate ect, and the game engine will call them at the appropriate time. These are just the entry points, though. Feel free to define any function you like. Just bind a lambda to a variable:

```scheme
(let foo					// Functions are just variables you can call.
	(fn(x)					// This returns x^2. All operators are prefix.
		(* x x)))		
```

If you want to do more than one thing in a function (which is usually the case), you can just do this:

```scheme
(let bar					// This function returns (x + x)^2.
	(fn(x)
		(set x (+ x x))
		(* x x)))
```

This is roughly equivalent to the following Rust code:

```rust
fn bar(some_number: u32) -> u32
{
	let mut x = some_number;
	x += x;
	x *= x;
	x
}
```

But what about declaring variables INSIDE the lambda? Well, we can do that, too.

```scheme
(let bar					// This function returns (4 + 4)^2.
	(fn()
		(let x 4)
		(set x (+ x x))
		(* x x)))
```

Now, you're probably asking, why all the parentheses? Aren't they ugly and unnecessary? Well, they actually greatly simplify programming. Lisp is homoiconic. Homoiconicity is a rather complicated concept, but it basically boils down to this: the syntax (the way you write it) and the structure (the way you execute it) are almost identical. Now, how does this help us? Do we even care? Well, yes. We do. Because if you code something in C, it gets translated to assembly and that's it. You can't really change it without recompiling the program. Other programming languages can actually rewrite themselves DURING execution. Lisp takes this a step further, because there really is no difference between code and data. Everything, and I mean EVERYTHING is a list, in the form of an S-expression, 

```scheme
("like" ("this" "one," ("for") "example")).
```

The thing is, if you quote that list, it's actually perfectly valid lisp. Quoting simply tells the interpreter "Don't evaluate this. It's data, not code". If you want to execute that quoted list later on, you can just ```scheme (eval 'list-name) ``` it (or ```scheme (eval (quote list-name)) ``` it, if you prefer to be verbose).