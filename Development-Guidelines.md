# Tools

* Unity 2019.4 LTS
* JetBrains Rider (For CSharp development)
* DrawIO (For charts and mock-ups)

# Git-Workflow

The main branch only holds working versions of the project. When implementing a new feature you start with a feature branch based on the main branch.

The name of the feature branch will be feature/name-of-the-issue-in-kebab-case. If you work on an issue named "New Feature" the name of the branch would look like that: `feature/new-feature`. If the issue is finished, your feature branch will be merged into the main branch.

# Commit Style

```
type(scope): message

body
```
* types: feat, fix, style, refactor, ... (the types are documented [here](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#type))
* scope: e.g. editor (just the package you are working on) or * for general changes
* message: a short description of the changes
* body: an optional longer description

# CSharp
## Documentation

In Rider, you can press **Ctrl + Q** on a variable/function in order to show the corresponding documentation.

### Functions
Every docstring should contain a general description of the function, a description of the parameters, and a description of the return value.
```
/// <summary>
///     This function adds two numbers
/// </summary>
/// <param name="x">Description for the first param</param>
/// <param name="y">Description for the second param</param>
/// <returns>The sum of both parameters</returns>
private int Sum(int x, int y)
{
    return x + y;
}
```

### Data Members
Every data member should be documented in the following way:
```
/// <summary>
///     This is the description of a data member
/// </summary>
public int dataMember;
```

### Other Code
Normal code should be documented like that:
```
// This is a test variable
int test = 1;

// Increase the test variable
test++;
```

## Naming Conventions
The variable namings must match the given conventions in Rider.