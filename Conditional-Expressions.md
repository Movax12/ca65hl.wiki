<p>&nbsp;</p>

<p>&nbsp;The conditional&nbsp;macros generate branch instructions based on the condition passed. In the simplest&nbsp;form they expect an expression of both a 6502 flag name as a single uppercase character:&nbsp;<strong>C, Z, N, V</strong>. ( They will also accept G symbolizing &#39;greater than&#39;, but this should be avoided where possible due to it requiring two branch instructions to evaluate and&nbsp;<a href="http://www.6502.org/tutorials/compare_beyond.html#2.2">better options</a>&nbsp;being available.) As well as a keyword:&nbsp;<strong>set</strong>&nbsp;or&nbsp;<strong>clear</strong>. Due to this, one should avoid using&nbsp;<strong>C Z N V G</strong>&nbsp;or&nbsp;<strong>clear</strong>&nbsp;or&nbsp;<strong>set</strong>&nbsp;as identifiers.</p>

<p>&nbsp;</p>

<p>In the simplest&nbsp;use in an if statement:</p>

<pre>
if C set
; do code here if C flag is set
endif</pre>

<p>&nbsp;</p>

<p>Also accepted: Any number of negate signs in front of the condition:</p>

<pre>
if ! C set
; do code here if C not set
endif</pre>

<p>&nbsp;</p>

<p>Using the&nbsp;<a href="http://www.cc65.org/snapshot-doc/ca65-12.html#ss12.7">C-style macros</a>&nbsp;in ca65, it&#39;s trivial to setup some more human friendly flag names:</p>

<p>&nbsp;</p>

<pre>
&nbsp;&nbsp; &nbsp;.define less &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;C clear
&nbsp; &nbsp; .define greaterORequal &nbsp; &nbsp; &nbsp;C set
&nbsp; &nbsp; .define carry &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; C set
&nbsp; &nbsp; .define zero &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Z set
&nbsp; &nbsp; .define equal &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Z set
&nbsp; &nbsp; .define plus &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;N clear
&nbsp; &nbsp; .define positive &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;N clear
&nbsp; &nbsp; .define minus &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; N set
&nbsp; &nbsp; .define negative &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;N set
&nbsp; &nbsp; .define bit7 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;N set
&nbsp; &nbsp; .define overflow &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;V set
&nbsp; &nbsp; .define bit6 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;V set
&nbsp; &nbsp; .define bitset &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Z clear

&nbsp; &nbsp; .define greater &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; G set &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ; Use greater and less/equal macros to simulate this functionality.
&nbsp; &nbsp; .define lessORequal &nbsp; &nbsp; &nbsp; &nbsp; G clear</pre>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>The .define inline macro substitute any of these flags with the identifiers above. Included is the file&nbsp;<strong>ca65hl_defines.h&nbsp;</strong>that can be edited to customize this and some other features of the macro pack.</p>

<p>&nbsp;</p>

<h3><strong>Macro &quot;Functions&quot; and Inline Code Expressions</strong></h3>

<p>&nbsp;</p>

<p>&nbsp; &nbsp; If the expression does not match a flag definition as&nbsp;described&nbsp;above, and is not an indentifier (variable), the macro will attempt to execute the passed value as a macro or instruction. If you have defined a macro to be called in this way, it could use the&nbsp;statement&nbsp;<strong>set_flag_test </strong>or<strong> setFlagTest&nbsp;</strong>which should be followed by a valid flag definition. The flag setting defined is what you can think of as &#39;true&#39; when compared to boolean logic.&nbsp;</p>

<p>&nbsp;</p>

<p>Example:</p>

<p>&nbsp;</p>

<pre>
.macro reg_is_negative reg
&nbsp; .if .xmatch(reg,a)
&nbsp; &nbsp; cmp #0
&nbsp;.elseif .xmatch(reg,x)
&nbsp; &nbsp; cpy #0
&nbsp;.elseif .xmatch(reg,y)
&nbsp; &nbsp; cpx #0
&nbsp;.else
&nbsp; &nbsp;.error &quot;No register passed.&quot;
&nbsp;.endif
&nbsp; setFlagTest N set&nbsp;&nbsp; &nbsp;  ; tell the conditional statement to test the N flag, could also use &#39;negative&#39;
.endmacro&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;; when using this macro, &#39;N set&#39; could be thought of as true, N clear is false.
</pre>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>The macro defines which cpu flags to test and can then be used thus:</p>

<pre>
if reg_is_negative a
;code
endif</pre>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>&nbsp; &nbsp; As well, assembly code can be used to determine the condition, with any number of assembly statements and macros&nbsp;separated&nbsp;by colons. In this way, if&nbsp;<strong>set_flag_test&nbsp;</strong>is not used to define the cpu flag, the double equal can be used (==) or the not equal (!=) followed by the flag to be tested. &nbsp;The latter will invert the flag to be tested. Example:</p>

<p>&nbsp;</p>

<pre>
if lda MyVariable : tay : dey == zero
; do code if MyVariable is equal to 1
endif</pre>

<p>Another Example:</p>

<pre>
if jsr inRange == C set&nbsp;
&nbsp;; do stuff if in range
endif</pre>

<p>&nbsp;</p>

<p><strong>Note: Using the == or != symbol is a way of defining which flag to test and is not truly equality.</strong>&nbsp;It could be thought of as &quot;If this&nbsp;<em>results&nbsp;</em>in this flag being set then the expression is TRUE.&quot;</p>

<h3><strong>Logical AND/OR Support</strong></h3>

<p>&nbsp;</p>

<p>&nbsp; &nbsp; All conditional statements support logical AND and OR in the the expression, with the default operators &nbsp;<strong>&amp;&amp; &nbsp;</strong>and<strong>&nbsp;||&nbsp;</strong>(which will also match&nbsp;<strong>.and&nbsp;</strong>and&nbsp;<strong>.or&nbsp;</strong>tokens in ca65.)&nbsp;These will actually be scanned for first in a conditional expression and generate multiple branches, with the only limitation being that&nbsp;<strong>all ORs must be before all ANDs in the same parentheses&nbsp;level. AND logic will always take&nbsp;precedence.&nbsp;</strong></p>

<h3><span style="color:#000000">Parentheses&nbsp;</span></h3>

<p>&nbsp;</p>

<p>Parentheses can be placed around all expressions (for readability) but aren&#39;t needed:</p>

<pre>
if lda foo == zero goto myLabel
</pre>

<p>Is the same as:</p>

<pre>
if (lda foo == zero) goto myLabel</pre>

<p>&nbsp;</p>

<p>Parentheses can be used to generate complex branching logic:</p>

<p>&nbsp;</p>

<pre>
if (( lda foo == negative &amp;&amp; ldx bar == zero) || lda foo == zero) &amp;&amp; (ror bar == C set || ldx baz : inx == zero) goto myLabel</pre>

<p>&nbsp;</p>

<p>Parentheses can be used in any order to help create complex branching logic. The only limitation being that all OR comparisons must be before all AND in the same parentheses level. Parentheses can be used to work around this limitation.</p>

<p>&nbsp;</p>

<div>Parentheses should also be used to have the macro code ignore an enclosed section if required. For example, if your inline macro or code uses characters in its parameters that would normally be recognized as part of a conditional expression, you can enclose the parameters in&nbsp;parentheses&nbsp;and it will be ignored.&nbsp;This is especially useful with some on the integrated macro support.</div>

<div>&nbsp;</div>

<div>Example:</div>

<pre>
if mySuperCoolMacro foo &amp;&amp; bar goto myLabel</pre>

<div>In this fictitious example, the macro, mySuperCoolMacro, requires the &#39;&amp;&amp;&#39; to be passed. This will be parsed by the <strong>if</strong> and cause an error. To work around this:</div>

<div>
<pre>
if mySuperCoolMacro(foo &amp;&amp; bar) goto myLabel</pre>
</div>

<div>The macro will have to check for, and remove any parentheses, but the &amp;&amp; will be ignored by the <strong>if</strong> macro.</div>

<div>
<h3>&nbsp;</h3>

<h3>Braces (Curly Brackets)</h3>
</div>

<div>&nbsp;</div>

<div>Curly braces should be used to enclose the entire parameter line if including any commas for any reason, such as an inline index instruction:</div>

<pre>
if { ldx list,y == negative }
; some code
endif</pre>

<h3>&nbsp;</h3>

<h3>Implied Register Loading and Expression Evaluation</h3>

<div>&nbsp;</div>

<div>If a condition references an identifier alone, the macro code will default to using the accumulator&nbsp;to load the identifier via a <strong>lda</strong>&nbsp;instruction. As well, if no flag is&nbsp;specified&nbsp;with either the double equal (==), not equal (!=) or&nbsp;<strong>set_flag_test</strong>, and the macro has found what seems to be valid assembly code or an identifier, it will default to using&nbsp;<strong>Z clear</strong>&nbsp;to simulate a non-zero result as true. Example:</div>

<div>
<pre>
if myFlag&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;; myFlag is a variable, it gets loaded into reg A, and is evaluated as true if it is non-zero
; myFlag code
endif

; this will generate the same code as above:
if lda myFlag != zero
; my Flag code
endif
</pre>
</div>

<div>&nbsp;</div>

<h3>Inverting logic</h3>

<div>&nbsp;</div>

<div>By default, the logical &#39;boolean not&#39; operator is&nbsp;<strong>not</strong>&nbsp;or&nbsp;<strong>! &nbsp;-&nbsp;</strong>there are two matches that are&nbsp;functionally the same. You can negate an individual condition, or en entire expression in parentheses:</div>

<div>&nbsp;</div>

<div>
<pre>
if !myFlag
; Don&#39;t do this unless the flag is clear/false
endif

; this will generate the same code as above:
if lda myFlag == zero
; my Flag code
endif
</pre>
</div>

<div>With parentheses:</div>

<pre>
if !((C set &amp;&amp; Z set) || N clear) goto a_label</pre>

<div><a href="https://www.assembla.com/spaces/ca65hl/wiki/av7Laguwer4PkLacwqjQYw">Home</a></div>

<div>&nbsp;</div>

<p>&nbsp;</p>