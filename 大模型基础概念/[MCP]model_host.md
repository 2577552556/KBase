host-->model:
system prompt(60000+ tokens:role tool HowToUse ...)
user prompt(first:task_information)(then:environment_detail)

model-->host:
: OPENROUTER PROCESSING
<!-- sse返回中若当前行是以冒号开始，则代表当前行是注释，不包含具体内容 ，作用是保持链接，注释内容不重要-->
: OPENROUTER PROCESSING
: OPENROUTER PROCESSING
: OPENROUTER PROCESSING
data: {...}


...


不同的agent-host使用的返回规范是不同的，例如cline，使用的就是xml；
