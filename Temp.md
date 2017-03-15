import std.stdio;

import std.string;
import std.array;
import std.variant;

enum Tag {
	BLOCK_START = "{{",
	BLOCK_END = "}}",
	VARIABLE_START = "{%",
	VARIABLE_END = "%}",
	COMMENT_START = "{#",
	COMMENT_END = "#}"
}

struct Expression {
	
	
	
	Expression[] childExpressions;
}

void main() {
	testTags();
}

//void render(string data, ALIASES...);

// {{ }} prints the result of an expression evaluation;
// {% %} executes statements.
void testTags() {
	string value = "{{ }}";
	string ifoperator = "if online == false";
	writeln(ifoperator.split(" "));
}

//{% if online == false %}
//    <p>Our website is in maintenance mode. Please, come back later.</p>
//{% endif %}

class Parser {
	
}
