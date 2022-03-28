# Implementation

Popis základních pravidel implementace našich projektů.

## Agilní vývoj SCRUM
* týdenní interval, stand up co 2 dny

[https://potifob.cz/SCRUM](https://potifob.cz/SCRUM)

## Jira
Jira je softwarový nástroj pro evidenci chyb a problémů při vývoji softwaru nebo řízení projektů, vyvíjený společností Atlassian. Jira podporuje a usnadňuje proces řízení projektů a požadavků, nabízí flexibilní a uživatelské nástroje pro řízení a sledování pracovníků při výkonu plnění úkolů.

<img width="1200" alt="image" src="https://user-images.githubusercontent.com/58640322/160425463-b1f48517-2025-4d3a-9b5e-e9102eb34f7c.png">


## Jira task life-cycle
Životní cyklus úkolů v systému Jira Software

<img src="https://user-images.githubusercontent.com/58640322/160421544-f3eff093-2f94-4912-92a6-087c1a90331b.JPEG" width="600"/>


## Git
Verzovací systém [github.com](github.com)


### WorkFlow
Postup průchodu stavy u úkolu a práci s verzovacím systémem.

<img src="https://user-images.githubusercontent.com/58640322/160420187-56ce036d-34bc-440c-91e4-527205af3e54.JPEG" width="600"/>

## Naming convention

```ts
foo: string = "Hello"
interface Foo{
name: string
age: number
}

const fn = (val:string):string => {
return val
}

class Greeter {
  greeting: string;
 
  constructor(message: string) {
    this.greeting = message;
  }
 
  greet() {
    return "Hello, " + this.greeting;
  }
}
 
```