# Introduction to Rulify 🔥

Hello, _tester_! Thank you for accepting to test this project! This is a brief documentation / guide for Rulify.

**REMEMBER: Your goal is not to create perfect flows — quite the opposite. You should create flows that are logically incorrect, redundant, conflicting, and incomplete. Then, just click** `✨Test` **to check for errors! Afterward, you can fix them, test again, and finally click** `Run`.

## Data Types 🧾

| NAME     | DESCRIPTION                                 |
| -------- | ------------------------------------------- |
| `number` | represents numeric data (it's a _float_)    |
| `bool`   | boolean, can be `true` or `false`           |
| `text`   | represents textual data (it's a _string_)   |

## Operators 📑

| Operator             | Applicable to                            | Result                            |
| -------------------- | ---------------------------------------- | --------------------------------- |
| `+`                  | `number` → sum<br>`text` → concatenation | `1+2=3`, `'a'+'b'='ab'`           |
| `-`                  | `number`                                 | `5-3=2`                           |
| `*`                  | `number`                                 | `2*3=6`                           |
| `/`                  | `number`                                 | `6/3=2`                           |
| `=`, `!=`            | all                                      | Structural Equality/Inequality    |
| `<`, `<=`, `>`, `>=` | `number`                                 | Comparison                        |
| `and`, `or`          | all                                      | Propositional Logic               |
| `not`                | `bool`                                   | Negation                          |

## Text Functions 📜

| Function Name  | What it does                                | Example                 |
| -------------- | ------------------------------------------- | ----------------------- |
| `length`       | Returns the length of the text.             | `length(name)`          |
| `contains`     | Checks if `item` is in `container`.         | `contains(name, 'vi')`, |
| `startsWith`   | Checks if the text starts with `prefix`.    | `startsWith(name, 'A')` |
| `endsWith`     | Checks if the text ends with `suffix`.      | `endsWith(name, 'S')`   |

> Note that the second argument of the functions must be passed in single quotes ('), not double quotes ("), regardless of the argument's length.

## Example! 🛠️

Let's create a simple example to solidify the ideas presented so far. This flow aims to **check whether a person should enlist in mandatory military service** (inspired by Brazilian rules: male, 18+ years old, not an only child).

### Create initial node and variables

Create a new flow, name it "Mandatory Military Service" (and write a description if you want). <br>
When entering the editor, create a `Start` node and add the following variables.

| Name       | Type     | Required Variable |
| ---------- | -------- | ----------------- |
| age        | `number` | No                |
| gender     | `text`   | No                |
| only_child | `bool`   | No                |

At the end of this step, your flow should look like this:

```mermaid
flowchart TD
    id1(("Start")) --> id2(("+")) --> id3(("End"))
```

---

### Create the first condition

Click the `+` button right below the start node, select the `Conditional` type. Name the node `Legal Age` and paste the following expression:

```
age >= 18
```

Then, click `Create node` to add it to the decision flow (_and take the opportunity to rename the `End` nodes to avoid confusion_):

```mermaid
flowchart TD
    id1(("Start")) --> id2(("+")) --> id3{"Legal Age"}
    id3 -->|True|id4(("+")) --> id5(("End T"))
    id3 -->|False|id6(("+")) --> id7(("End F"))
```

---

### Add logical error

Our logic is very good so far, which is not good...<br>
Let's add a bit of inconsistency to this flow!<br>
To do this, create a new conditional node on the true branch of the `Legal Age` node. Give it any name, like `Inconsistent`, and paste:

```
age < 18
```

Notice that this expression contradicts the previous expression: if `age >= 18`, then `age < 18` is impossible. Let's keep it this way to see what the `✨Test` function returns.

```mermaid
flowchart TD
    id1(("Start")) --> id2(("+")) --> id3{"Legal Age"}
    id3 -->|True|id4(("+")) --> id5{"Inconsistent"}
    id3 -->|False|id6(("+")) --> id7(("End F"))
    id5 -->|True|id8(("+")) --> id9(("End T"))
    id5 -->|False|id10(("+")) --> id11(("End F2"))
```

**Now, save and click** `✨Test`**! What was the result?**

> You probably saw that the `End T` node is unreachable. This happens because the condition `age >= 18 and age < 18` is impossible to satisfy.<br>
> Although this case is trivial, identifying inconsistencies in more complex expressions can be quite laborious. Try creating your own expressions!

---

### Add redundancy

Let's change the expression of the `Inconsistent` node to the following:

```
age >= 18 and (startsWith(gender, 'M') or startsWith(gender, 'm'))
```

It seems like everything is okay now, right? Let's verify by saving and testing the flow again!

> Now all `End` nodes were reached and have a real case (✅ icon in the top left corner of the node). However, the `Inconsistent` node presents a _`⚠️warning`_. By clicking on the icon you will see the message:
>
> ```
> The expression "age >= 18 and (startsWith(gender, 'M') or startsWith(gender, 'm')"
> can be simplified to just "(startsWith(gender, 'M') or startsWith(gender, 'm')".
> Parts suggested for removal: "age >= 18"
> ```
>
> Even though the expression is valid, there are optimizations that can be made! Simplifying the expression improves the flow's cohesion.

---

### Break the flow

Let's accept the previous suggestion and simplify the expression of the `Inconsistent` node:

```
startsWith(gender, 'M') or startsWith(gender, 'm')
```

Now, let's break the flow by removing the `End F2` node. To do this, click on it with the left mouse button and select `🗑️Delete`. Your flow will look like this:

```mermaid
flowchart TD
    id1(("Start")) --> id2(("+")) --> id3{"Legal Age"}
    id3 -->|True|id4(("+")) --> id5{"Inconsistent"}
    id3 -->|False|id6(("+")) --> id7(("End F"))
    id5 -->|True|id8(("+")) --> id9(("End T"))
```

**Save and test again!**

> The _`⚠️warning`_ of the `Inconsistent` node now indicates:
>
> ```
> This node has branches without conclusion.
> Uncovered constraints: "age >= 18", "not (startsWith(gender, 'M') or startsWith(gender, 'm'))"
> ```
>
> That is, there is no handling for when the variable `age` is greater than or equal to 18 and the variable `gender` does not start with "M" or "m".

---

### Fix flow

Finally, let's fix and complete the flow.

- re-add the missing `End` node;
- rename the `Inconsistent` node to `Male`;
- create a new conditional node on the true branch of the `Male` node. Name it `Not Only Child` and paste the following expression:

```
not only_child
```

Your flow will look like this:

```mermaid
flowchart TD
    id1(("Start")) --> id2(("+")) --> id3{"Legal Age"}
    id3 -->|True|id4(("+")) --> id5{"Male"}
    id3 -->|False|id6(("+")) --> id7(("Minor"))
    id5 -->|True|id8(("+")) --> id9{"Not Only Child"}
    id5 -->|False|id10(("+")) --> id11(("Female"))
    id9 -->|True|id12(("+")) --> id13(("Must Enlist"))
    id9 -->|False|id14(("+")) --> id15(("Only Child"))
```

You can customize the responses of each `End` node:

> node `Minor`
>
> ```json
> { "must_enlist": false, "reason": "is under age" }
> ```

> node `Female`
>
> ```json
> { "must_enlist": false, "reason": "gender is female" }
> ```

> node `Only Child`
>
> ```json
> { "must_enlist": false, "reason": "is an only child" }
> ```

> node `Must Enlist`
>
> ```json
> { "must_enlist": true, "reason": "meets all requirements" }
> ```

**Done! Now you can save and test once more to ensure everything is right.**<br>
With the flow completely correct, you can click `Run`, allowing you to copy the concrete cases generated in `✨Test`.

## Conclusion

Now it's your turn! Create your own flows, introduce errors on purpose, and then fix them.<br>

Once again, thank you for testing **Rulify!**
