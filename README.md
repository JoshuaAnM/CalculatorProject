# Calculator App

A simple mobile calculator built with React Native, TypeScript, and Expo during my freshman year of college. This was an early learning project developed by following a video tutorial to gain hands-on experience with mobile application development.

## Features

- Basic addition, subtraction, multiplication, and division
- Calculator keypad with clear and backspace controls
- Light and dark mode toggle
- Reusable button components
- Dynamic display sizing for longer numbers

## Technologies

- React Native 0.72.5
- React 18.2
- Expo SDK 49
- TypeScript
- React Hooks and Context API

## Project structure

| File or directory | Purpose |
| --- | --- |
| `App.tsx` | Application entry point and theme toggle |
| `src/components/MyKeyboard.tsx` | Calculator keypad, display, and arithmetic logic |
| `src/components/Button.tsx` | Reusable calculator buttons |
| `src/context/ThemeContext.tsx` | Theme context |
| `src/styles/` | Colors and shared styling |
| `assets/` | Application icons and splash screen |

## Running locally

Clone the repository and install dependencies:

```bash
git clone https://github.com/JoshuaAnM/CalculatorProject.git
cd CalculatorProject
npm ci
npm start
```

Use a compatible Expo development environment or an Android/iOS simulator. This project uses the older Expo SDK 49, so a current Expo Go installation may not support it without an SDK upgrade.

## Learning outcomes

This project helped me become familiar with component-based UI development, state management, event handling, application styling, and mobile development workflows.

## Known limitations

The arithmetic logic uses integer parsing, so decimal calculations are not fully supported. Percentage and sign-toggle buttons are present in the interface but do not have completed calculation logic. Division-by-zero handling is also not implemented explicitly.

## Acknowledgments

This was a tutorial-guided freshman-year project, rather than an independently designed production application. Credit goes to the original video tutorial creator; the original tutorial link is not currently documented.

**Developer:** Joshua An
