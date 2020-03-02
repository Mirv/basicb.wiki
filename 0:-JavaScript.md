* Naming in JS - [Link](https://medium.freecodecamp.org/javascript-naming-conventions-dos-and-don-ts-99c0e2fdd78a)
* VueJS w/o CLI - [Link](https://medium.freecodecamp.org/how-to-create-a-vue-js-app-using-single-file-components-without-the-cli-7e73e5b8244f)
* Virtual dom from scratch - [Link](https://www.youtube.com/watch?v=85gJMUEcnkc&ab_channel=TechTalksYLD)
* Common Mistakes - [Link](https://medium.freecodecamp.org/common-mistakes-to-avoid-while-working-with-vue-js-10e0b130925b)
* How to Build Vue Components like a Pro - [Link](https://blog.bitsrc.io/how-to-build-vue-components-like-a-pro-fd89fd4d524d)
* 7 Ways to Define VueJS templates - [Link](https://vuejsdevelopers.com/2017/03/24/vue-js-component-templates/)
* Avoid Dom mounted VueJS tempaltes - [Link](https://vuejsdevelopers.com/2017/09/17/vue-js-avoid-dom-templates/)
* https://medium.freecodecamp.org/how-to-improve-your-javascript-skills-by-writing-your-own-web-development-framework-eed2226f190
* https://medium.com/dailyjs/stop-painful-javascript-debug-and-embrace-intellij-with-source-map-6fe68eda8555
* https://medium.com/dailyjs/tracing-or-debugging-vue-js-reactivity-the-computed-tree-9da0ba1df5f9
* https://medium.com/dailyjs/i-never-understood-javascript-closures-9663703368e8
* https://medium.com/dailyjs/data-visualization-libraries-for-react-developers-in-2019-a2b9c01262f8
* [Dynamic Promise Chains (3 ways to sync with asynch)](https://medium.com/better-programming/dynamic-promise-chaining-af9c5cb87f2e)

```<div id="app"></div>
new Vue({
  el: '#app',
  components: {
    App
  },
  render: h => h(App);  // ES6 compliant*
}) 
```
`*` See History of render - [Link](https://github.com/vuejs-templates/webpack-simple/issues/29#issuecomment-312902539)

---

VueJS reactivity - [Link](https://vuejsdevelopers.com/2017/03/05/vue-js-reactivity/) - aka  If you add/delete property after Vue has instantiated.  Vue does not know about it. - EX: lifehook cycle.  So you either `Vue.set(<whatever>, <blah>)` or `var <whatever> = <blah>;`.  Vue wraps array methods like push, splice etc so they will also trigger view updates.