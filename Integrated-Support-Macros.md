<p>There are two macros that are included as a part of this package that allow some more intuitive HL-like coding in assembly. One is an comparison&nbsp;macro. The other is&nbsp;primary&nbsp;for&nbsp;assignment, or moving a byte value through some steps including loading and storing.</p>
Comparison Macro

<div>&nbsp;</div>

<div>This macro is called <strong>comp</strong>&nbsp;and can be called by itself if desired:</div>

<pre>
lda foo
comp a &lt; #$FE&nbsp;&nbsp; &nbsp;; output a cmp #$FE instruction</pre>

<div>It is designed to be used inline with a conditional expression. For example,&nbsp;in an if&nbsp;statement&nbsp;since it sets the flag to be tested depending on the operator. For example:</div>

<pre>
lda height
if comp a &gt;= #$F0
&nbsp; &nbsp; ; too high code
endif
</pre>

<div>Here, the comp macro is called (expanded) by the if macro and the rest of the expression is passed to comp for evaluation. It generates a small amount of code for the&nbsp;comparison&nbsp;of the accumulator to the constant. (In this case <strong>cmp #$F0</strong>). It then uses <strong>set_flag_test</strong>&nbsp;to set the flag condition to C set. It can be used fine this way, but to integrate it more:</div>

<div>
<pre>
if lda height : comp a &gt;= #$F0
&nbsp; &nbsp; ; too high code
endif</pre>
</div>

<div>But knowing that the&nbsp;accumulator&nbsp;will be used by default if a recognized identifier is found:</div>

<div>
<pre>
if height : comp a &gt;= #$F0
&nbsp; &nbsp; ; too high code
endif</pre>
</div>
&nbsp;

<div>The point of this was&nbsp;integration of the macro. The conditional macro code knows about comp.&nbsp;</div>

<div>It will scan for valid comparison operators: = &lt;&gt; &gt; &lt; &gt;= &lt;=</div>

<div>If it finds any of these where there should be a macro or instruction, it will pass that section of code to comp for evaluation:</div>

<div>&nbsp;</div>

<div>
<pre>
if height : a &gt;= #$F0
&nbsp; &nbsp; ; too high code
endif</pre>
</div>

<div>But, since the comp macro can recognise identifiers as well:</div>

<div>
<pre>
if height &gt;= #$F0
&nbsp; &nbsp; ; too high code
endif</pre>
</div>

<div>If you wish to use another register, it will recognize and use the appropriate comparison instruction:</div>

<div>
<pre>
if x &lt; #$60
&nbsp;&nbsp; &nbsp;;..
endif


if y = foo
&nbsp;&nbsp; &nbsp;;..
endif

if ldy height &gt;= #$F0
&nbsp; &nbsp; ; too high code
endif
</pre>
</div>

<div>&nbsp;</div>

<div>If you wish to use 8-bit signed comparisons, one can do so by including &#39;signed&#39; in front of the comparison:</div>

<div>
<pre>
if signed xVelocity &gt;= #(&lt;-10)
&nbsp; &nbsp; ; too high code
endif

; Parentheses also okay:
 
if signed (xVelocity &gt;= #(&lt;-10))
&nbsp; &nbsp; ; too high code
endif</pre>
</div>

<div>(Remember all recognized symbols that should be ignored by the high-level macros should be enclosed in parentheses, like the &#39;&lt;&#39; here to force the low byte.)</div>

<div>&nbsp;</div>

<div>The signed code is somewhat smart and will try to optimize for the fastest method of comparing signed values.&nbsp;</div>

<div>Ideas for this were gathered from:<a href="http://www.6502.org/tutorials/compare_beyond.html#5">http://www.6502.org/tutorials/compare_beyond.html#5</a></div>

<div>This means that the value of the accumulator will be changed. If you wish the value of the accumulator to remain &#39;static&#39;:</div>

<div>
<div>&nbsp;</div>

<pre>
; don&#39;t save A:
staticSignedCompare -

; or, save A:

staticSignedCompare +</pre>
</div>

<p>If staticSignedCompare is turned on, additional code will be generated that maintains the value of the accumulator.</p>

<div>&nbsp;</div>
MB macro support:

<div>&nbsp;</div>

<div>The <strong>mb</strong>&nbsp;macro is designed to make moving byte values and performing byte operations easier, with a bit of higher level syntax. Used alone, it requires an assignment operator:&nbsp;</div>

<pre>
mb a := foo
</pre>

<div>This would output the expected: <strong>lda foo</strong></div>

<div>
<div>The macro determines what instructions to generate for the commands/values is on the right side of an assignment and assign it to whatever is on the left. It&#39;s quite flexible at figuring out what to do.</div>

<pre>
mb foo := bar&nbsp;</pre>

<div>So, foo and bar can both be either a 6502 register or memory address (variable). If for example:</div>

<pre>
mb x := a&nbsp;</pre>

<div>It will output a <strong>tax</strong> instruction. The left side is limited to a memory address or register, but the right side can also be a simple expression, using a single register.</div>

<pre>
mb x := CurrentWorld + #1 &amp; #%00000111</pre>

<div>&nbsp;</div>

<div>It will figure out the right side is going to have to use the accumulator due to the operators, output the correct code ending with a <strong>tax</strong>. If the assignment was the accumulator, there would be no output for the assignment (since the accumulator is already holding the result). <strong>Evaluation is limited to simply scanning from left to right</strong>, there is no implied or explicit precedence.</div>

<div>&nbsp;</div>

<div>If you have two variable names and no indication of the register to use, the default is to use the accumulator. This can be overridden as:</div>

<pre>
mb x, var1 := var2
; output:
; ldx var2
; stx var1</pre>

<div>This only forces the register on the right side - if the left side is a different register assignment still happens with the register indicated.</div>

<div>&nbsp;</div>

<div>Forcing is only useful where it is not obvious what must be used, though you could force it all the time if you wanted to be explicit - you will get an error if you try to force an index register with functionality that requires the accumulator. Code that specifies a register after the assignment operator (:=) will behave the same as a forced register. ( y := x + 3 will force using reg x on the right side.)</div>
</div>

<div>&nbsp;</div>

<div>Operators supported:</div>

<pre>
&amp;     bit and
|     bit or
^     bit eor
+     add, clear carry 1st
+c    add with carry
-     sub, set carry 1st 
-c    sbc with carry
&lt;&lt;    shift reg a left&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;(followed by a constant value)
&gt;&gt;    shift reg a right       (followed by a constant value)
*     multiply&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;(followed by a constant value that is a power of 2)
/     divide&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;(followed by a constant value that is a power of 2)</pre>

<div>&nbsp;</div>

<div>
<div>If you want to use math at build to generate a constant, enclose the constant in parentheses and the macro code will skip it and pass it to the assembler:</div>

<pre>
mb a := #(FOO * 4 + 2) &nbsp;&nbsp; &nbsp; ; just generate: lda #(FOO * 4 + 2)</pre>

<div>&nbsp;</div>
</div>
<strong>Extended&nbsp;Syntax</strong>

<div>&nbsp;</div>

<div>As well, when using <strong>mb</strong>, you can use an alternate syntax for indexing values. For example:</div>

<pre>
; traditional assembly:
lda foo + 3
; mb macro:
mb a := foo[ 3 ]</pre>

<div>You can also index with x, or y as allowed by the 6502 instruction set:</div>

<div>
<pre>
; traditional assembly:
lda foo + 3, y&nbsp;
; mb macro:
mb a := foo[ 3 + y ]</pre>
</div>
<br />
<br />
<strong>Integration Into Conditional Expression Evaluation</strong>

<div>&nbsp;</div>

<div>When processing a conditional statement, if any operators are found that are valid within the <strong>mb</strong>&nbsp;macro, they will be evaluated. Either the assignment operator (:=), or any operators valid on the right side. If operators are found on the right side only, no assignment will take place, but the evaluation will. For example:&nbsp;</div>

<pre>
if foo &gt;&gt; 1 == carry set
&nbsp;&nbsp; &nbsp;; bit zero of foo is set&nbsp;
endif
; or
if foo &amp; #%00000001
&nbsp;&nbsp; &nbsp;; bit zero of foo is set, since the default condition is non-zero is true
endif
; or 
</pre>

<p>if foo &amp; #%00100101 = #%00100101<br />
&nbsp;&nbsp; &nbsp;; if all bits match do code<br />
endif</p>

<div>&nbsp;</div>

<div>Note: in these examples, the accumulator will be changed, but &#39;foo&#39; will not.</div>

<div>&nbsp;</div>
