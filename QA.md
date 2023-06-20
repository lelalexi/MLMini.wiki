# Quality Assurance (QA)
## Testing

At the beginning, most of tests were done by having classes with their properties access modifier internal/public and then inside the tests, checking for those properties being updated or whatever behavior is expected.
It does not pass long to know this was a great issue, cause everyone was able to read and mostly modify properties values and, with it, modifying the class behavior in a way that was not thought.
So in this last revision, the code is tested using the "Black-Box" technique, where knowing the inputs and playing with those knowing on which the output is gonna be we can tests a code block behaviour without having to worry/relying on the implementation. 
The tools/frameworks used to test this project are:
- XCTests
- Quick & Nimble
- SnapshootTesting by PointFree

## CI/CD Integration

The project has a `CircleCI` pipeline integrated with Github, using `fastlane` as nexus between CircleCI and the project.
Fastlane has been configured to do code linting using SwiftLint, code building and testing.
All the jobs and job's steps have meaningful and easy to understand given names.
 