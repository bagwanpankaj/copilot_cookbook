`@workspace` - Works within the current project
  - @workspace/fix fix line of code
`@terminal` - Works within terminal
  - `@terminal/explain` - Terminal Explain Command, explains the prompts

`@vscode` - Explain or help with VS Code Shortcuts

## Github Copilot CLI Tool

[CLI Tool Guide](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-in-the-cli)

1.) Login using `gh auth login`
2.) Install Copilot CLI Extensions using `gh extension install github/gh-copilot`
3.) Upgrade CLI Command

  `gh extension upgrade gh-copilot`

## Comment driven prompts (VSCode Snippets)

Go to Code -> Settings -> Configure Snippets
OR
`@vscode` how to create a code snippet

## Inline chat

1.) Select line(s) of code and right click and Select 'Start in Editor'

## Prompt Shortcuts

```
#selection and others
```

## Generate Documentation

Select and right click -> Copilot -> Generate Docs

## Convert from JS to Python

```
#selection convert to python
```

```
#selection convert to python using fastapi
```

## List available commands in Github Chat

Simply type `/` in chat window

## React with Copilot

https://github.com/tomphill/copilot-with-react

Video Carsh Course: https://www.youtube.com/watch?v=HVFSgIVXcD4

```
@workspace /new Scaffold a new React JS project
```

Github copilot usage `create-react-app`, which is no longer recommended way to create react project. Recommended `Vite`

## Generate Test for React using Copilot

```
@workspace /test Generate unit test for selected code
```

## When to use ChatGPT

When you need to generate code using design images.

Upload images in chat GPT and use prompt "Mimic the functionality in images provided using React JS and TypeScript. Do not include any styling in your response"

## Other AI Tools

1.) Claude.ai
2.) Vercel v0.dev
3.) Cursor AI (A forked VSCode editor for AI)
    - Rule file to control AI prompts

### Enable Agent Mode

In VS Code, open Github Copilot Chat, Select 'Copilot Edits' and at the bottom of chat box, click on dropdown that says 'Edit' and select Agent. Use Claude 3.7

### Custom Instructions with Github Copilot

- Open Copilot menu
- Click on Instructions
- Create new Instruction File
- Select Location for Instruction (default .github/instructions)
- Enter name for Instruction file

Modify `applyTo` to have regex for files to apply to (i.e `**.tsx`)

Uses markdown

**Default/Global Instructions**

- Create a file named `copilot-instructions.md` under .github directory
- This file is attached to every github chat as reference

**How to use Instructions**

- Attach File
- Select Instructions
- Select Instruction name

### Bonus Courses

https://www.udemy.com/course/github-spark/?referralCode=18C2E31759E06C4C1A4C

https://www.udemy.com/course/learn-cursor-ai/?referralCode=D670DC663663AD81E121

https://www.udemy.com/course/nextjs-postgresql/?referralCode=4C58829613957532E0C0

https://www.udemy.com/course/tanstack-start/?referralCode=6B535F36A18C81060E91

https://www.udemy.com/course/nextjs-firebase/?referralCode=7A688D935FCD8EE87E7C

https://www.udemy.com/course/next-auth-js/?referralCode=2DD12ED98FFE2264928A

https://www.udemy.com/course/shadcn-ui/?referralCode=9BD15934CF78810643AB

https://www.udemy.com/course/tailwind-css-zero-to-hero/?referralCode=91611503A7E185BBC495

https://www.udemy.com/course/astro-js-wordpress/?referralCode=52C5B5D605B8C93F521B

https://www.udemy.com/course/wordpress-gutenberg-block-development/?referralCode=27A46DC183EAB2DB3F47

https://www.udemy.com/course/nextjs-chatgpt/?referralCode=2CB7DFDC9A91F4EBDB76

https://www.udemy.com/course/next-js-ai/?referralCode=CF9492ACD4991930F84E

https://www.udemy.com/course/next-js-wordpress/?referralCode=49EB7D4FC7617F4FD9F7


https://www.udemy.com/course/udemy-course-creation-for-web-developers/?referralCode=717D4840DB4612306CCA

https://www.udemy.com/course/gatsby-js-prismic-netlify/?referralCode=EA6EBA3E161913C0E729
