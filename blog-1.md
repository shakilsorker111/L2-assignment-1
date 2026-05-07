# Why is `any` a Type Safety Hole and Why is `unknown` Safer?

## Introduction

TypeScript is popular because it adds type safety to JavaScript. However, using the `any` type removes many of TypeScript’s safety features. That is why developers often call `any` a “type safety hole”.

A safer alternative is `unknown`. It forces developers to check the type before using the value. This process is called **type narrowing**.