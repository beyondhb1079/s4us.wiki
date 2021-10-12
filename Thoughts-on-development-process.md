I've been thinking about how we can:
- Make sure our code is robust
- Make sure our code is consistent
- Make sure our code is readable and digestable for new developers

Some thoughts that have come to mind:
- Adding tests and perhaps writing/providing better testing frameworks for our tests.
  - Every component really ought to have a test, even if it just verifies that the component loads.
  - We need to identify best testing practices.
  - Perhaps there are opportunities to refactor common test functionality.
- Requiring tests for new components and new code branches.
- Import statement format. E.g. we could do any of these formats
  - ```jsx
    import * as Mui from '@mui/material';
    const Component = () => (<Mui.Button .../>);
    ```
  - ```jsx
    import { Button, Link, ... } from '@mui/material';
    const Component = () => (<Button .../>);
    ```
  - ```jsx
    import Button from '@mui/material/Button';
    const Component = () => (<Button .../>);
    ```
- Import statement order. We usually import from `React` at the top, but what about the other packages? We could also separate them into groups too separated by a blank line.
- We could be better about documenting exported names. This would help the developer use them in other places.
- In weird edge cases, we should provide links pointing to documentation that helps explain why the quirk is needed.
- We could provide better documentation and tooling for new developers that want to join the project.


Josue