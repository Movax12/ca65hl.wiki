<p><strong>CA65HL</strong></p>

<p><strong>&nbsp; Overview</strong></p>

<p>This is a macro package for use with the ca65 assembler (from the cc65 cross development package) that adds high-level functionality to the assembler. There is no library or 6502 code used, it only extends the syntax and functionality of the assembler. At this point it is targeted for compatibility with the NMOS 6502, so some code generated will not use more advanced features of the 65c02 or higher. All code generated corresponds directly to underlying assembly and with an understanding of the macro code, all assembly code can still be controlled directly in almost every case. The macros have no ability to optimize based on the previous code used; the programmer/developer must be aware of what optimizations are available.</p>
<p>The main feature is **if** flow control. The **if** statement is based on 6502 CPU flags and branch statements, not an evaluation of a Boolean expressions. Loop statements are essentially the same thing and use the same code.  

<p>&nbsp;</p>

<p>Note: Please use a recent snapshot version of ca65,&nbsp;available&nbsp;as part of the cc65 package, avaliable here:&nbsp;<a href="https://github.com/cc65/cc65">https://github.com/cc65/cc65</a></p>

<p>&nbsp;</p>

<p>All code structures are nest-able:</p>

<p>&nbsp;</p>

<h2><a href="https://github.com/Movax12/ca65hl/wiki/Conditional-Expressions">1. Conditional Expressions</a></h2>

<div>
<h2><a href="https://github.com/Movax12/ca65hl/wiki/If-Statement">2. If Statement</a></h2>
</div>

<div>
<h2><a href="https://github.com/Movax12/ca65hl/wiki/Loop-Structures">3. Loop Structures</a></h2>
</div>

<div>
<h2><a href="/wiki/show/ca65hl/Integrated_Support_Macros">4. Integrated Support Macros</a></h2>
</div>
