## Writing Unit Tests for React components
A unit test on a React component should

- use the *unconnected* component, so as to test it independently from the store
- pass all required data for the test via props, including callback functions (use [`jest.fn()`](https://jestjs.io/docs/en/mock-functions) to create mocks)
- use enzyme's [`shallow()`](https://airbnb.io/enzyme/docs/api/shallow.html) function to obtain the shallow render tree
- only assert on the render tree that is defined in the component's `render()` function, but **not** on the trees of child React components. Use the [`matchesElement`](https://airbnb.io/enzyme/docs/api/ShallowWrapper/matchesElement.html) method on the Enzyme render tree for this.

As an example, consider the following component:

```jsx
export class SomeComponent extends Component {
  render() {
    const numIdents = this.props.identifiers.length;
    return (
      <div>
        {
          Object.values(this.props.identifiers).map(ident => (
            <ChildComponent ident={ident} />
          ))
        }
        <button onClick={() => this.props.doSomething(numIdents)}>
          Do something!
        </button>
      </div>
    );
}

const mapStateToProps = ({ identifiers }) => { identifiers };
const mapDispatchToProps = { doSomething };

export default connect(mapStateToProps, mapDispatchToProps, SomeComponent);
```

This would be the corresponding unit test:

```jsx
import { shallow } from 'enzyme';

// Import the unconnected component
import { SomeComponent } from '../src/components/SomeComponent';

// Child components can be connected, we don't assert on any of their children
import ChildComponent from '../src/components/ChildComponent';

describe('SomeComponent', () => {
  const idents = [4, 8, 15, 16, 23, 42];

  it('should render properly', () => {
    const mockFn = jest.fn();
    const wrapper = shallow(
      <SomeComponent identifiers={idents} doSomething={mockFn} />
    );

    // We only assert what the *shallow* render tree looks like, the only thing we care about
    // in the `ChildComponent` children is if they're passed the right props.
    expect(wrapper.matchesElement(
      <div>
        <ChildComponent ident={4} />
        <ChildComponent ident={8} />
        <ChildComponent ident={15} />
        <ChildComponent ident={16} />
        <ChildComponent ident={23} />
        <ChildComponent ident={42} />
        {/* Note that you don't have to include all the props, only those you want to verify */}
        <button>Do something!</button>
      </div>
    )).toBe(true);
  });

  it('should call the correct prop on clicking the button', () => {
    const doSomethingMock = jest.fn();
    const wrapper = shallow(
      <SomeComponent identifiers={idents} doSomething={doSomethingMock} />
    );
    wrapper.find('button').simulate('click');
    expect(doSomethingMock).toHaveBeenCalledTimes(1);
    expect(doSomethingMock).toHaveBeenLastCalledWith(6);
  });
});
```

## Running the test suite
All tests are run from the root directory of the project.
```sh
$ npm test # an alias of npm run test
```

Running the test suite not headless.

```sh
$ HEADLESS=false npm test
```

Watching files and then rerunning tests

```sh
$ npm run test:watch # note you need to provide "run"
```

Running a specific test

```sh
$ npm test componentPlugins # will match tests to "componentPlugins" argument
```

Also works with `test:watch`

```sh
$ npm run test:watch componentPlugins
```

### Using the debugger in tests
You can use the debugger built into node when running the tests.  Begin by placing `debugger` statements anywhere in code or tests that you would like to have console/debug access to.

Now run the tests under the node debugger:

```sh
$ node --inspect-brk node_modules/.bin/jest --runInBand --c jest.json
```
Now go to `chrome://inspect` and click on the `inspect` link under `Remote Target` (which should be a localhost link).

The debugger is at the first line of the jest test harness itself. You can begin the test suite by pressing "Play"/"Resume" button in the console debugger.

See Jest's [documentation](https://jestjs.io/docs/en/troubleshooting) for more info
