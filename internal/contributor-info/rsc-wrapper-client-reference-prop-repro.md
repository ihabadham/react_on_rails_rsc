# RSC wrapper client-reference prop repro

## Scope

This note records a focused runtime repro for the wrapper-based stylesheet fix shape:

```js
const HeaderRef = registerClientReference(...);
const Header = wrapWithStylesheetLink(HeaderRef, headerModuleUrl);
```

The question was whether that wrapper is transparent to React Flight in all server-rendered shapes.

## Subject

- Package: `react-on-rails-rsc`
- Runtime state: wrapper-based stylesheet runtime before the later metadata-shape refactor
- Commit tested: `98cf92f0f6e792c5390640c550977713d7183dc7`
- Package version at that commit: `19.0.5-rc.1`

The repro used the checkout's own built runtime entrypoints:

- `./dist/server.node.js`
- `./dist/react-server-dom-webpack/server.node.js`

## Result matrix

| Case | Shape | Result |
| --- | --- | --- |
| Direct render | `<Header title="normal" />` | Succeeds. Flight reaches the inner client reference and serializes the stylesheet link. |
| Rendered child / donut-style composition | `<Outer><Header title="donut" /></Outer>` | Succeeds. Flight serializes both client references and the stylesheet link. |
| Raw client reference as component prop | `<Outer Component={HeaderRef} />` | Succeeds. Flight serializes the prop as a client reference. |
| Wrapped export as component prop | `<Outer Component={Header} />` | Fails. Flight receives an ordinary server function as a prop. |

The observed wrapper identity check was:

```json
{
  "headerRefIsClientReference": true,
  "wrappedHeaderIsClientReference": false,
  "wrapperFunctionName": "__rfwn_wrapped"
}
```

The failing case produced this Flight serialization error:

```text
Functions cannot be passed directly to Client Components unless you explicitly expose it by marking it with "use server". Or maybe you meant to call this function rather than return it.
  <... Component={function __rfwn_wrapped}>
                 ^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Interpretation

The wrapper is transparent when React renders it as a server component:

1. React sees `<Header />` where `Header` is the wrapper function.
2. React calls the wrapper on the server.
3. The wrapper returns a stylesheet link plus the original client reference element.
4. React Flight then serializes the original client reference.

The wrapper is not transparent when the wrapped export is passed as an unrendered value:

```jsx
<Outer Component={Header} />
```

In that shape, React is serializing props for `Outer`. It does not call `Header`; it tries to serialize the `Component` prop value itself. Because the wrapper value is an ordinary function rather than a tagged client reference, Flight rejects it as a function prop.

So the verified incompatibility is not donut-style rendered children. It is component-as-value serialization after replacing the exported client reference with a wrapper function.
