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

Now, you're probably asking, why all the parentheses? Aren't they ugly and unnecessary? Well, they actually greatly simplify programming. Just take my word for it, for now. Something that you might also have noticed is that, in lisp, there really is no difference between code and data. Everything, and I mean EVERYTHING is a list, in the form of an S-expression, 

```scheme
("like" ("this" "one," ("for") "example")).
```

If you quote that list, it's actually perfectly valid lisp. Quoting simply tells the interpreter "Don't evaluate this. It's data, not code". If you want to execute that quoted list later on, you can just ```(eval 'list-name)``` it (or ```(eval (quote list-name))``` it, if you prefer to be verbose).


The grammar should look something like this:

```
program				::= { list } 									//	(<foo> <bar> <baz>)
list 				::= "(" { (atom | list) } ")"   				//	(<nobody> <cares> (<what> (<this>) <is>))
atom 				::= identifier | data   						//	cdr or 3.14159 or "foobar" or 0xdeadbeef

identifier			::= primitive | symbol
primitive 			::= "let"  | "fn"  | "cond"  | "cons"  | "quasiquote"
						"car"  | "cdr" | "delay" | "force" | "unquote"
						"eval" | "eq?" | "quote" | "atom?" | "list"
symbol 				::=	<ext_alpha_char> { <ext_alphanum_char> } 	//	These are the "ext": +-.*/<=>!?:$%_&~^

data				::= <decimal_int>   |
						<hex_int>   	| 
						<binary_int>	|
						float   		|
						string  		|
						quoted-list
float 				::= [ "-" ] <1-9> { <0-9> } "." { <1-9> } | "0." { <0-9> }
string 				::= <double_quote> { <UTF-8_char> } <double_quote>
quoted-list			::= <single_quote> list
```

Macros will probably be added after we finish implementing the core language.