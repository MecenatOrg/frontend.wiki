# Naming and code structure
## Casing
We use PascalCase for React Component names and TypeScript entity names such as of type, interface, class, enum etc.
We use camelCase for local variable names, object props, function arguments, class members, function names, global scope constants, JSX attributes etc.
Sometimes we use SCREAMING_SNAKE_CASE for constants designating reusable special values being hard-coded with string or number literals.
Neither Hungarian notation nor snake_case is not applicable to our code-base.
## Keep index files for re-exports only
Having actual logic inside of index file makes the meaning of it highly dependent on a folder in which it's located and also makes it harder to find through fuzzy search.
```
// Good
export * as MyComponent from './MyComponent'
 
// Bad
export const MyComponent = () => <span>MyComponent</span>
```
## Also use index files to bind State and Component
Components should be self-contained and decoupled from global state. Likewise, state should also not include anything else other than state business logic.
```
import Component from './container'
import addState from './state'
 
export default addState(Component)
```
## Selectors naming
Name selectors with "selectSomething" and selector creator functions with "createSomethingSelector", e.g.:
```
// Good
export const selectCountry = createSelector(...)
export const createCarRouteListSelector = (name: string) => createSelector(...)
 
// Bad
export const getCountry = createSelector(...)
export const getCarRouteList = (name: string) => createSelector(...)
export const selectCarRouteList = (name: string) => createSelector(...)
```
## Order of import statements
In general, imports should use the resource absolute path. Relative paths should be used when importing resources within the component's scope.
The order of imports should be:
●	Global libraries
●	Everything starting with app/or server/, not being app/features/occasions
●	Everything starting with app/features/occasions
●	All relative imports, these should be grouped accordingly.
Please keep imports within each group in the alphabetical order. Example:
```
// global libraries
import { Button } from '@carnext/ui';
import React from 'react';
 
// application resources
import { Util } from 'server/request/util';
 
// occasions resources
import { SomeEnum } from 'app/features/occasions/enums';
import { Background } from 'app/features/occasions/molecules';
 
// local resources
import { MyInterface, Props } from './types';
```
## Events and their handlers
Please prefix event names with onXxx and their respective handlers with handleXxx, not vice versa. For example:
```
// Good
class Page extends React.PureComponent {
    handleClick = () => {
        alert('Clicked!');
    }
 
    render() {
        return <AwesomeButton onClick={this.handleClick} />;
    }
}
```
## Empty line spacing and code groups
Empty line spacing is more of a matter of taste, but please please try to make it meaningful, use it to group code of the same semantics.
```
// Good
const { placeholder } = this.props;
const { value } = this.state;
 
return <div>{value || placeholder}</div>;
 
// Bad
const { value } = this.state;
 
const { placeholder } = this.props;
return <div>{value || placeholder}</div>;
 
// Good
const AwesomeButton = styled.button`
    margin: 8px 16px;
    padding: 4px;
 
    background-color: azure;
    color: white;
`;
 
// Bad
const AwesomeButton = styled.button`
    color: white;
    padding: 4px;
    margin: 8px 16px;
    background-color: azure;
`;
```
## Use of typings
Please use TypeScript to your advantage, but please do not clutter the code with unnecessary typings.
TypeScript is capable of inferring types in most (if not all) of the cases, just make sure the original data source is typed properly.
```
interface PrerequisiteState {
    value: string
}
 
interface AppState {
    prerequisite: PrerequisiteState
}
 
const selectPrerequisite = (state: AppState) => state.prerequisite; // return value is properly typed automatically
 
// Good
const selectValue = createSelector(
    selectPrerequisite,
    prerequisite => prerequisite.value // "prerequisite" is properly typed automatically
);
 
const value = selectValue(state); // "value" is typed as "string" automatically
 
// Bad
const selectValue = createSelector(
    selectPrerequisite,
    (prerequisite: PrerequisiteState) => prerequisite.value // typing here is excessive
);
 
const value: string = selectValue(state); // typing here is excessive
```
## Dependency tree within the codebase
Please try to keep the dependency tree close to the actual multitree structure, not a directed graph.
This way we'll keep the application behavior more predictable, and regression testing easier to project, rather than having everything uncontrollably depend on anything.
Namely:
```
\shared
    -- sharedFile.tsx
 
occasions
    -- feature1
        -- feature1File.tsx
        -- utils.ts
    -- feature2
        -- feature2File.tsx
```
With the file structure like that, it IS alright to import
●	sharedFile.tsx from any occasions feature folder, because shared is actually shared
●	utils.ts from feature1File.tsx, because utils are local and specific to feature1 folder
It's NOT alright to import
●	utils.ts from sharedFile.tsx, because utils are specific for very particular non-shared code. If you want to reuse it, consider moving the required utils code into shared folder
●	feature1File.tsx from feature2File.tsx, because features must be isolated from each other. If you want to reuse some code there, consider moving the required code into shared
## Redux action naming
The current agreement on the project is to follow this pattern for naming actions:
@@feature/sub-area/DO_SOMETHING[_SUFFIX]
where optional suffix could be SUCCESS or ERROR, designating the anchor point for reaction to either action success or error respectively.
Example:
```
export enum ActionTypes {
    LOAD_CONTENT = '@@occasion/content/LOAD_CONTENT',
    LOAD_CONTENT_SUCCESS = "@@occasion/content/LOAD_CONTENT_SUCCESS",
    LOAD_CONTENT_ERROR = "@@occasion/content/LOAD_CONTENT_ERROR"
}
```
# React specifics
## Avoid using deprecated lifecycle methods
The lifecycle methods below will be deprecated completely in React 17. Please avoid using them in your code.
●	componentWillMount
●	componentWillReceiveProps
●	componentWillUpdate
You can find more information about the React updates by the following links:
https://reactjs.org/blog/2018/03/27/update-on-async-rendering.html
https://reactjs.org/docs/react-component.html
## Avoid using constructor for class Components
If in constructor you forget to call `super` with `props` passed down, bad things are gonna happen.
Also, inline initialization is shorter and easier to read. Example:
```
// Good
class Counter extends Component<Props, State> {
    state = {
        value: this.props.defaultValue
    };
}
 
// Bad
class Counter extends Component<Props, State> {
    constructor(props: Props) {
        super(props);
        this.state = {
            value: props.defaultValue
        };
    }
}
```
## Styled-components vs CSS modules
We use styled-components library, and that means we avoid using *.css/scss files as much as we can.
CSS styling is done within the toolkit provided by the aforementioned library except for these cases:
●	there's a dynamic value provided from JS context potentially having 100+ of different variations, for example width calculated dynamically; in this case, it's better to put such a value into the style attribute, so that we won't have 100+ of new CSS classes injected dynamically into the page which is a potential performance issue.
●	the target element lies outside the React control, for example the <html> or <body> tag; for these we could have some global style setters.
## The use of React.Fragment
We agreed that there's no difference whether or not to use <>{...}</> or <React.Fragment>{...}</React.Fragment>.
Use whatever fits your liking.
## Functional components vs class components
We strive to use functional components over their class analogues whenever it's possible.
Use React.memo(...) once you want an analogue of React.PureComponent.
Functional components are considered more light-weight for the React runtime, also they look cleaner in code.
Example:
```
// Good
export const AwesomeButton = ({ text, onClick }): Props => (
    <button onClick={onClick}>{text}</button>
);
 
// Bad
export class AwesomeButton extends React.Component {
    render() {
        const { text, onClick } = this.props;
        return (
            <button onClick={onClick}>{text}</button>
        );
    }
}
```
## Component prop ordering
Please order component props alphabetically, but please try to keep them in groups like these:
●	value props
●	events
●	data- or aria- props
Example:
```
// Good
interface Props {
    color: Color;
    value: string;
    onClick(): void;
    ['data-e2e-id']: string;
}
 
// Bad
interface Props {
    ['data-e2e-id']: string;
 
    value: string;
    onClick(): void;
    color: Color;
}
```
## State file
We split pages into their "dumb" UI representation, and their "smart" part that has nothing to do with the actual UI.
These are called container.tsx and state.tsx respectively. The latter one wraps the given UI and does everything necessary for state/data management.
state.tsx
```
export function withState(WrappedComponent) {
    return class StateInjector extends React.PureComponent<Props> {
        static fetchData: FetchData = ({ dispatch }) => {
            dispatch(new occasionsActions.LoadCars({ source: SOURCE }));
 
            return dispatch(
                new WaitFor({
                    actions: [occasionsActions.ActionTypes.LOADED_CARS]
                })
            );
        };
 
        componentWillMount() {
            this.props.resetFilters({ filterKeysToKeep: [] });
        }
 
        componentDidMount() {
            const { cars, loadCars } = this.props;
 
            if (!cars) {
                loadCars();
            }
        }
 
        render() {
            return <WrappedComponent {...this.props} />;
        }
    };
}
 
export const mapDispatchToProps = (dispatch: Dispatch) => ({
    loadCars: options => dispatch(new occasionsActions.LoadCars(options)),
});
 
export const mapStateToProps = createStructuredSelector<
    AppState,
    Partial<ContainerProps> & Partial<Props>
>({
    cars: selectors.selectCars
});
 
const withConnect = connect(
    mapStateToProps,
    mapDispatchToProps
);
 
export default compose(
    withRouter,
    withConnect,
    withState
);
```
container.tsx
```
export class Page extends React.PureComponent<ContainerProps> {
    static defaultProps = {
        loading: true,
        cars: []
    }
 
    render() {
        const { cars, loading } = this.props;
        return (
            <Loader loading={loading}>
                <CarList cars={cars} />
            </Loader>
        );
    }
}
```
index.ts
```
import Page from './container';
import addState from './state';
 
export default addState(Page);
```
 
# Performance pitfalls
## PureComponent and children
The children property is no different to any other property for a PureComponent. It means that if say you have <MyComponent> taking children and used like this:
```
<MyComponent>
    <OtherComponent />
</MyComponent>
```
Then all the benefits of PureComponent’s shallowCompare are gone. Every time the code above executes, it generates a new object instance for OtherComponent, and/or a new array of children if there are multiple children passed. Thus the prop is getting a new reference, thus our PureComponent just effectively became an ordinary Component (or even worse, since it does an unnecessary shallowCompare on every update).
Solution is basically not use PureComponent when you have to pass any children inside of it.
## PureComponent and selectors
Sometimes you can write or encounter a selector written like this:
`const getLocations = (state: AppState) => state.locations || [];`
Now, if you map the value from such a selector to your PureComponent, then you are going to get a new instance of an empty array assigned now and then which also defeats the purpose of PureComponent’s special implementation.
To fix this on the side of PureComponent, make sure your component has a default value for a prop that could potentially be getting an undefined value:
```
static defaultProps = {
    locations: [],
}
```
On the side of the selector you have to either use memoization, or return a closure-defined empty array (the same over multiple runs), or just return undefined. Either way, make sure that the selector returns the same result given the same input multiple times in a row.
## PureComponent and callback props
Again, <MyComponent onClick={e => alert(‘hey’)} /> receives a new instance of the function on each execution. The common pattern to avoid this is to store the handler instance as a field within the instance of the consumer class, like this:
```
class MyParentComponent extends PureComponent {
    handleClick = e => alert(‘hey’);
 
    render() {
        return <MyComponent onClick={this.handleClick} />;
    }
}
```
## Any component and DOM events
Similarly to previous if the event handler is generated mindlessly on each run, apart from making the PureComponent ineffective it also leads to assigning a new event handler to the underlying DOM node, which is even more expensive in terms of performance leaking. Please watch your handlers.
## Avoid unnecessary ownProps in mapDispatchToProps
Once you define the second argument to mapDispatchToProps, it will be called on each time any of the component's ownProps changes, and thus all the lambda functions you create in mapDispatchToProps will be recreated. This could also lead to unnecessary DOM event reassignments (if those actions are used directly as DOM event handlers).
## Avoid creating memoized selectors against functions with global state parameter
The global state: AppState reference changes all the time, on each state update. Thus, creating a memoized selector provides for such a function practically zero benefits, while preventing some (potentially significant) amounts of memory from garbage collection.
```
// Good
export const selectCountries = (state: AppState) => state.countries;
 
export const selectFirstCountry = createSelector(
    selectCountries,
    countries => countries && countries[0]
);
 
// Bad
export const selectCountries = memoize((state: AppState) => state.countries);
```
