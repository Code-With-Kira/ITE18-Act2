# SOFTWARE DESIGN DOCUMENT (SDD)
# Activity 2 – Build Your Own Reusable Components

## 1. Project Overview

### 1.1 Project Name
Student Information Website

### 1.2 Activity
ITE 18 – Activity 2: Build Your Own Reusable Components

### 1.3 Project Description
The Student Information Website is a simple web application developed using Nuxt.js and Vue 3. It demonstrates component-based development by creating reusable components that can be used throughout multiple pages.

Instead of repeatedly writing the same HTML elements, the application will use individual Vue components for the website navigation, footer, student information cards, information cards, and buttons.

The application will also demonstrate the use of Vue props to pass information from parent components to child components.

### 1.4 Main Objective
To understand component-based development, component reusability, and the use of props in Vue 3 by developing a functional student information website.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Nuxt.js | Application framework |
| Vue 3 | Component-based development |
| TypeScript | Type checking, if configured |
| HTML5 | Website structure |
| CSS3 | Website styling |

Use the default Nuxt project configuration and existing dependencies. Do not install unnecessary libraries.

---

## 3. Project Scope

### 3.1 Included Features

The application must include:

1. A reusable website navigation component.
2. A reusable website footer component.
3. A reusable student information card.
4. A reusable information card containing a title and description.
5. A reusable customizable button.
6. At least three student cards displaying different student information.
7. Vue props for passing data to reusable components.
8. Multiple pages that reuse the same header and footer.

### 3.2 Excluded Features

The application does not require:

- Database integration.
- Backend development.
- User authentication.
- Student registration.
- Create, Read, Update, and Delete (CRUD) operations.
- Admin dashboard.
- External API integration.
- Complex search and filtering functionality.

Use static sample data for all student information.

---

## 4. Project Structure

Follow the standard Nuxt project structure.

```text
IT18-Activity-2/
│
├── app/
│   ├── components/
│   │   ├── AppHeader.vue
│   │   ├── AppFooter.vue
│   │   ├── StudentCard.vue
│   │   ├── InfoCard.vue
│   │   └── AppButton.vue
│   │
│   ├── pages/
│   │   ├── index.vue
│   │   ├── students.vue
│   │   └── about.vue
│   │
│   └── app.vue
│
├── public/
│   └── images/
│
├── specs.md
├── package.json
├── nuxt.config.ts
└── tsconfig.json
```

If the initialized Nuxt project uses a different structure, preserve its existing configuration and adapt the implementation.

---

## 5. Reusable Component Specifications

All five required components must be created inside `app/components/`.

### 5.1 AppHeader.vue

**Purpose:** Display the website navigation.

**Requirements:**
- Display the website name or logo.
- Include navigation links for Home, Students, and About.
- Navigate to the corresponding pages.
- Maintain consistent styling.
- Support desktop and mobile layouts.

**Reusability Requirement:**

The same AppHeader component must be displayed on multiple pages. Do not create separate headers for individual pages.

### 5.2 AppFooter.vue

**Purpose:** Display the website footer.

**Requirements:**
- Display the website name.
- Include a short description or copyright notice.
- Maintain consistent styling across pages.

**Reusability Requirement:**

The same AppFooter component must be displayed on multiple pages. Do not duplicate its HTML structure.

### 5.3 StudentCard.vue

**Purpose:** Display information about an individual student.

**Required Props:**

| Prop | Data Type | Description |
|---|---|---|
| name | String | Student's full name |
| studentId | String | Student identification number |
| course | String | Student's degree program |
| yearLevel | String | Student's current year level |
| image | String (optional) | Student profile image |

**Requirements:**
- Receive student information through Vue props.
- Display the student's name.
- Display the student ID.
- Display the student's course.
- Display the year level.
- Display a profile image when provided.
- Provide a fallback image or placeholder if no image is provided.
- Use a consistent card layout.

**Important Implementation Rule:**

Student information must not be hardcoded inside StudentCard.vue. The parent page must provide the information through props.

The same StudentCard component must be reused to display different students.

### 5.4 InfoCard.vue

**Purpose:** Display reusable information containing a title and description.

**Required Props:**

| Prop | Data Type | Description |
|---|---|---|
| title | String | Heading or title of the information card |
| description | String | Description or information content |

**Requirements:**
- Receive the title through props.
- Receive the description through props.
- Display both values correctly.
- Support different information on different pages.
- Maintain consistent styling.

### 5.5 AppButton.vue

**Purpose:** Provide a reusable and customizable button.

**Required Props:**

| Prop | Data Type | Description |
|---|---|---|
| label | String | Text displayed inside the button |
| color | String | Button color |

**Requirements:**
- Receive the button label through props.
- Receive the button color through props.
- Apply the corresponding color style.
- Provide a default color when no color is specified.
- Support different button labels and colors.
- Use a semantic HTML button element.

**Example Usage:**

```vue
<AppButton label="View Students" color="green" />
<AppButton label="Learn More" color="blue" />
<AppButton label="Contact Us" color="orange" />
```

The same AppButton component must be used for all button variations.

---

## 6. Website Page Specifications

The application will contain three simple pages to demonstrate component reuse.

### 6.1 Home Page – index.vue

**Purpose:** Introduce the Student Information Website.

**Required Content:**
- AppHeader component.
- Welcome heading.
- Short introduction to the website.
- At least one InfoCard component.
- At least one AppButton component.
- AppFooter component.

**Expected Behavior:**
- The navigation links must work.
- The welcome section must introduce the purpose of the website.
- The button should perform a simple action, such as navigating to the Students page.

### 6.2 Students Page – students.vue

**Purpose:** Display student information using reusable student cards.

**Required Content:**
- AppHeader component.
- Students page heading.
- Short page description.
- At least three StudentCard components.
- AppFooter component.

**Sample Student Information:**

| Name | Student ID | Course | Year Level |
|---|---|---|---|
| Alex Johnson | 2026-001 | BS Information Technology | 3rd Year |
| Maria Santos | 2026-002 | BS Computer Science | 2nd Year |
| John Reyes | 2026-003 | BS Information Technology | 1st Year |

**Expected Behavior:**
- Display at least three different students.
- Reuse the same StudentCard.vue component.
- Pass different student information through props.
- Display the correct information for each student.

### 6.3 About Page – about.vue

**Purpose:** Explain the purpose of the website.

**Required Content:**
- AppHeader component.
- About page heading.
- Website description.
- At least one or more InfoCard components.
- AppFooter component.

**Expected Behavior:**
- Reuse the same header and footer.
- Display different information using InfoCard props.

---

## 7. Component Reusability and Data Flow

### 7.1 Component Reusability

The application must avoid repeating the same HTML structure for components that serve the same purpose.

For example:

- AppHeader is reused across all pages.
- AppFooter is reused across all pages.
- StudentCard is reused for different student records.
- InfoCard is reused for different information sections.
- AppButton is reused with different labels and colors.

### 7.2 Props Data Flow

Props must be used to transfer data from a parent component to a child component.

Example:

```text
Students Page (Parent)
       |
       | Student Information
       | Passed Through Props
       |
       v
StudentCard.vue (Child)
       |
       v
Displays Student Details
```

Example implementation:

```vue
<StudentCard
  name="Alex Johnson"
  student-id="2026-001"
  course="BS Information Technology"
  year-level="3rd Year"
/>
```

The child component receives the values and displays them.

**Important:** Props are passed from parent to child. Do not directly modify props inside child components.

---

## 8. User Interface and Design Requirements

### 8.1 Design Direction

Create a clean, modern, and student-friendly academic website.

### 8.2 Suggested Color Palette

- Primary: Dark Green
- Secondary: Gold or Orange
- Background: White or Light Gray
- Text: Dark Gray
- Cards: White with subtle borders and shadows

### 8.3 Layout Requirements

- Consistent header and footer.
- Clear page headings.
- Proper spacing between components.
- Consistent student card styling.
- Readable typography.
- Clear button labels.
- Simple hover effects.
- Responsive layouts.

### 8.4 Responsive Design

The website must adapt to different screen sizes:

- Desktop: Display multiple student cards in a row.
- Tablet: Display two cards per row when space allows.
- Mobile: Display one card per row.

---

## 9. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Display website navigation through AppHeader. | Required |
| FR-02 | Display website footer through AppFooter. | Required |
| FR-03 | Display student information through StudentCard. | Required |
| FR-04 | Pass student information through props. | Required |
| FR-05 | Display at least three student cards. | Required |
| FR-06 | Reuse the same header on multiple pages. | Required |
| FR-07 | Reuse the same footer on multiple pages. | Required |
| FR-08 | Display title and description through InfoCard props. | Required |
| FR-09 | Customize AppButton through label and color props. | Required |
| FR-10 | Navigate between the website pages. | Required |
| FR-11 | Support responsive layouts. | Recommended |

---

## 10. Development Constraints

1. Use Nuxt.js and Vue 3.
2. Create all five required components inside `app/components/`.
3. Use the existing initialized Nuxt project.
4. Use Vue props for passing component data.
5. Use static sample student information.
6. Do not duplicate reusable component structures.
7. Do not create unnecessary components beyond the activity requirements.
8. Do not install unnecessary third-party dependencies.
9. Keep the implementation beginner-friendly and understandable.
10. Preserve the existing Nuxt configuration.
11. Do not implement database or backend functionality.

---

## 11. Testing and Validation

| Test ID | Test Description | Expected Result |
|---|---|---|
| TC-01 | Open the Home page. | Home page loads successfully. |
| TC-02 | Open the Students page. | Students page loads successfully. |
| TC-03 | Open the About page. | About page loads successfully. |
| TC-04 | Inspect the header on different pages. | The same AppHeader component is reused. |
| TC-05 | Inspect the footer on different pages. | The same AppFooter component is reused. |
| TC-06 | Open the Students page. | At least three student cards appear. |
| TC-07 | Inspect student card information. | Each card displays its supplied prop values. |
| TC-08 | Change the AppButton label. | The displayed button text changes. |
| TC-09 | Change the AppButton color. | The button appearance changes. |
| TC-10 | Inspect InfoCard content. | The supplied title and description appear. |
| TC-11 | Test mobile responsiveness. | Components adapt to smaller screens. |
| TC-12 | Run the project. | No application errors occur. |

---

## 12. Acceptance Criteria

The activity is considered complete when:

- [ ] AppHeader.vue is created and reused on multiple pages.
- [ ] AppFooter.vue is created and reused on multiple pages.
- [ ] StudentCard.vue is created and receives student information through props.
- [ ] At least three different student cards are displayed.
- [ ] InfoCard.vue is created and displays a title and description through props.
- [ ] AppButton.vue is created and accepts label and color props.
- [ ] The application contains multiple working pages.
- [ ] Navigation between pages works.
- [ ] The website has a consistent and responsive layout.
- [ ] The application runs successfully.

---

## 13. Expected Deliverable

A working Student Information Website developed using Nuxt.js and Vue 3.

The website must demonstrate the following concepts:

1. Component-based development.
2. Creating reusable Vue components.
3. Passing data using props.
4. Reusing components across multiple pages.
5. Customizing components through props.

**Primary Learning Outcome:**

The developer should understand how to create a Vue component once, pass different data through props, and reuse that component in multiple places without repeatedly writing the same HTML structure.

---

**End of Software Design Document (SDD)**
