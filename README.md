> **This tool has moved.** The Regrade Tool is now part of Examazej as **Grade & Analyze**:
> https://shuffler.mshahrani.website/grade (source: https://github.com/mmogib/examazej).
> This repository is archived; 1.9.1 is its last version, and its site forwards to the new address.

# KFUPM Exam Grading Tool

A modern, client-side web application for re-grading MCQ-based exams and performing comprehensive item analysis. Built for the Department of Mathematics at King Fahd University of Petroleum & Minerals (KFUPM).

## Features

### Wizard-Based Workflow
Four-step guided process for exam grading and analysis:

**Step 1: Upload Student Data** (Required)
- Upload exam answer sheets (Excel or CSV format)
- **Download Template** dialog: generates a realistic answer file (.xlsx, grading-center layout) with simulated students, optionally from your Shuffler Question Map or Options Matrix, plus matching Step 3 files and the expected results (see "Template dialog" below)
- **Fuzzy column detection**: Accepts flexible column names (ID, Student ID, Code, Version, etc.)
- **Manual column mapping** if auto-detection fails
- Auto-detect number of questions
- Display summary: students, questions, exam versions
- Data persists across page refreshes (localStorage)

**Step 2: Re-grading** (Optional)
- Review and modify correct answers for each exam version
- Support for multiple correct answers per question (e.g., A, C, D)
- Visual warnings for questions missing correct answers (yellow highlight)
- Configurable points per question
- Download revised answer sheets and student results
- Choose: "Finish" (complete workflow) or "Continue to Item Analysis"

**Step 3: Item Analysis Upload** (Optional)
- **Format selection guide**: Interactive help to choose the right format
- **Fixed example files**: Three formats available (small fixed examples that match the fixed example in Step 1)
  - **Normal**: Basic question mapping (cross-version analysis only)
  - **Question Map**: With permutation data (full psychometric analysis) - from [Shuffler Tool](https://shuffler.mshahrani.website)
  - **Options Matrix**: WIDE format with option-level tracking - from [Shuffler Tool](https://shuffler.mshahrani.website)
- Auto-detect CSV format (OLD/NEW/WIDE/UNKNOWN)
- Manual column mapping for custom CSV formats
- **Code validation and mapping**:
  - Automatically detects code mismatches (e.g., "005" vs "5")
  - Interactive mapping interface with critical warnings
  - Validates correct answers against solution rows
- Detects permutation data for comprehensive analysis

**Step 4: Analysis Results**
Two types of analysis available:

**Cross-Version Analysis** (always available):
- Master question statistics across all exam versions
- Position mapping (shows which question appears where in each version)
- Performance comparison by exam code/version
- Support for multi-correct answers
- Support for alphanumeric exam codes (V1, A, 002, etc.)
- Download: `master-question-statistics.xlsx`, `exam-version-statistics.xlsx`

**Comprehensive Psychometric Analysis** (requires Question Map or Options Matrix format):
- **Help & Interpretation Guide**: Collapsible help section explaining all metrics
- **Interactive tooltips**: Hover over metrics for quick definitions
- Item difficulty (p-value) and discrimination index (D)
- Point-biserial correlation (r_pb)
  - Item r_pb correlates item correctness with the rest score. Option r_pb correlates selecting that option with the same rest score (total minus this item's awarded points). With one accepted answer, its correct option has the item's correlation.
- Test reliability (KR-20)
- Distractor efficiency analysis
- Decision recommendations (KEEP/REVISE/INVESTIGATE)
  - Detailed decision criteria cards (KEEP, REVISE, INVESTIGATE)
  - Example interpretation with explanations
- Quartile-based distractor analysis (T1-T4)
  - T1–T4 are score groups. Compute nominal ends ceil(25%, 50%, 75% × N) once and use the scores at those positions as cutoffs. Each student enters the highest group whose cutoff is reached; equal totals stay together, so groups can be unequal or empty.
  - D uses separate top/bottom groups of ceil(0.27 × N) students. Equal-score ties retain input row order; very small groups can overlap.
- Option-level statistics for each question
- Interactive UI with sortable tables and expandable question details
- Download: `item-analysis-comprehensive.xlsx`

### User Experience
- ✅ **Progress tracking**: Visual stepper showing current step and completion status
- ✅ **Flexible navigation**: Back, Next, Skip, Finish buttons as appropriate
- ✅ **State persistence**: All data saved to browser (survives page refresh)
- ✅ **Start Over**: Clear all data and restart (with confirmation dialog)
- ✅ **Client-side processing**: All data stays in your browser (privacy-first)
- ✅ **Responsive design**: Works on desktop and mobile devices

## Tech Stack

- **Framework**: Next.js 16 (React 19, TypeScript), static export
- **Styling**: Tailwind CSS + shadcn/ui
- **Excel Processing**: SheetJS 0.20 (client-side, installed from the official SheetJS CDN)
- **State Management**: React Context API + localStorage
- **Testing / Linting**: Vitest, ESLint 9
- **Deployment**: Netlify (static site)

## Supported Browsers

Chrome, Edge and Firefox 111+, Safari 16.4+ (the Next.js 16 baseline; all released in early 2023 or later).

## Getting Started

### Prerequisites
- Node.js 26 (LTS) and npm. The version is pinned in `.nvmrc`; Next.js 16 itself requires Node.js 20.9 or later.

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd exam-grading-app
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Building for Production

```bash
npm run build
```

This creates an optimized static export in the `out/` directory.

## Testing and Linting

```bash
npm test          # run the test suite once
npm run test:watch
npm run lint      # ESLint (Next.js core-web-vitals rules)
```

The tests in `tests/` use synthetic data only. If a local `sample_files/` folder exists (it is gitignored, because it may hold real exam data), `tests/samples.local.test.ts` also compares results on those files against a baseline stored in `sample_files/__baseline__/`. The first run writes the baseline. After an explained, intended change, update it with `npx vitest run tests/samples.local.test.ts -u`.

## Template dialog

Step 1's **Download Template** button opens a dialog that generates a synthetic exam for trying out or testing the app. Everything is simulated; there are no real students.

- **Exam:** either from the settings (questions, versions), or from your exam's Shuffler **Question Map** or **Options Matrix** (.csv), whose questions, versions, order and answer key are used.
- **Settings:** students (up to 5000), sections, seed (the same seed gives the same file), blank answers, planted problem questions, and with a Shuffler file a planted wrong key.
- **Grading-center scan errors** (optional): multiple marks printed as `X` (a share of answered questions; the app imports `X` as a blank), an unreadable ID digit `@`, and an unreadable section `@@`.
- **Files:**
  - the student data (.xlsx) in the grading-center layout: `form, ID, Section, Code, 1–125`, solution rows first (ID `000000000`, Section `00`);
  - the matching Question Map for Step 3 (and, without a Shuffler file, the matching Options Matrix and Normal files);
  - with a Shuffler file, your uploaded file unchanged, for your records; use the generated matching Question Map for Step 3 (some originals need changes before Step 3 can use them);
  - the expected results (.json): grades and item statistics computed independently of the app, from the exported data.
- **Version codes:** the generated files use 001, 002, ... for numeric Shuffler versions (1, 2, ...). Step 3 matches 1 to 001 (and so on) by itself; when it shows the code-mapping screen, accept the suggested binding. The expected results record your file's original codes too.

## Dummy Data for Testing and Demos

```bash
npm run gen:dummy                                   # 200 students, 20 questions, 4 versions, seed 42
npm run gen:dummy -- --students 60 --versions 2 --seed 7
npm run gen:dummy -- --from-shuffler path/to/EXAM_mapping.csv   # fake students for a real Shuffler exam
npm run gen:dummy -- --help
```

This writes one synthetic exam to `dummy_data/<name>/` (gitignored), in every form the app accepts:
- **Student data:** `.xlsx`, `.xls`, `.csv`, `.txt`, semicolon-separated, alternative headers, legacy solution rows, and a file that needs the manual column mapping.
- **Item analysis:** Normal, OLD, Question Map, Options Matrix, and unknown headers.
- **Expected results:** the grades before and after re-grading, plus reference statistics, so you can check the app's output.

Five problem questions are planted on purpose: a wrong key, a too-easy question, dead distractors, two accepted answers, and a question with no discrimination. The item analysis should flag them. Each folder's `README.md` explains every file. The app's template downloads come from the same generator.

## Deployment to Netlify

### Option 1: Deploy via Git
1. Push your code to GitHub
2. Connect your repository to Netlify
3. Netlify will automatically build and deploy. Per `netlify.toml`, it uses Node.js 26 and runs lint, tests and the build, so a failing check stops the deploy.

### Option 2: Manual Deploy
1. Build the project: `npm run build`
2. Drag and drop the `out/` folder to Netlify

### Option 3: Netlify CLI
```bash
npm install -g netlify-cli
netlify deploy --prod --dir=out
```

## File Formats

### Student Answer Data
- **Input**: `import_test_data.xls`, `.xlsx`, `.csv`, or `.txt`
  - Required columns: `ID` (student identifier), `Code` (exam version)
    - Flexible column names supported: "Student ID", "ID", "Matric" for ID column
    - Flexible column names supported: "Version", "Code", "Form Code" for Code column
  - Question columns: Sequential numbers (1, 2, 3...) or Q-prefix (Q1, Q2, Q3...)
  - **Solution rows**: `ID = "0"`, `Code = actual version` (e.g., "001", "002")
    - NEW format: Solution identified by ID="0"
    - OLD format (backwards compatible): ID="000000000"
  - Supports alphanumeric codes (V1, A, 002, etc.)
  - **Download Template** in Step 1 generates a file in the correct format

- **Output** (Step 2 - Re-grading):
  - `exam-data-regraded.xlsx`: Updated answer sheet with revised solutions
  - `student-grades.xlsx`: Student results with totals and percentages

### Item Analysis Data
- **Input** (Step 3):
  Three formats supported (download templates available in Step 3):

  1. **Normal Format**: Basic question mapping
     - Columns: `Version`, `Version Q#`, `Master Q#`
     - Provides: Cross-version analysis only
     - Use when: No option shuffling

  2. **Question Map** (Recommended): With permutation data
     - Columns: `Version`, `Version Q#`, `Master Q#`, `Permutation`, `Correct`
     - Provides: Full psychometric analysis + KR-20
     - Use when: Options are shuffled
     - Usually output from [Shuffler Tool](https://shuffler.mshahrani.website)

  3. **Options Matrix** (WIDE format): Option-level tracking
     - Columns: `Q`, `Option`, `Master_Correct`, `version_X_Q`, `version_X_Opt`
     - Provides: Same as Question Map (auto-generates permutation)
     - Use when: Detailed option position tracking needed
     - Usually output from [Shuffler Tool](https://shuffler.mshahrani.website)

  - Auto-detection of CSV format (OLD/NEW/WIDE/UNKNOWN)
  - Manual column mapping available for custom formats
  - **Format selection guide** in Step 3 helps choose the right format

- **Output** (Step 4):
  - `master-question-statistics.xlsx`: Average % correct per master question with position mapping
  - `exam-version-statistics.xlsx`: Performance statistics per exam version
  - `item-analysis-comprehensive.xlsx`: Full psychometric report (requires Question Map or Options Matrix)

## Usage

### Workflow 1: Re-grading Only
1. **Step 1**: Upload student answer sheet
2. **Step 2**: Review and modify correct answers → Click "Re-grade"
3. Download revised answer sheet and results
4. Click "Finish" to complete

### Workflow 2: Item Analysis Only
1. **Step 1**: Upload student answer sheet
2. **Step 2**: Click "Skip" (no re-grading needed)
3. **Step 3**: Upload item analysis CSV
   - System validates codes and correct answers
   - Map codes if mismatch detected
4. **Step 4**: Click "Compute Cross-Version Analysis" and/or "Compute Comprehensive Analysis"
5. Download analysis reports

### Workflow 3: Complete Analysis
1. **Step 1**: Upload student answer sheet
2. **Step 2**: Re-grade if needed → Click "Continue to Item Analysis"
3. **Step 3**: Upload item analysis CSV
4. **Step 4**: Compute both analyses
5. Download all reports

### Code Mapping (Step 3)
If exam version codes don't match between files:
- System detects mismatch (e.g., student data has "005", CSV has "5")
- Shows interactive mapping table
- **CRITICAL**: Incorrect mapping will produce wrong grades!
- Select correct mapping from dropdowns
- Click "Accept Mapping & Continue"

## Key Features

### Client-Side Processing
- ✅ **Privacy-first**: All data stays in your browser
- ✅ **No server required**: Works offline after initial load
- ✅ **Fast processing**: No network delays
- ✅ **Secure**: Data never leaves your device

### Smart Validation
- ✅ **Auto-detect question count**: Intelligently counts valid questions
- ✅ **Code normalization**: Handles numeric and alphanumeric codes
- ✅ **Multi-answer support**: Questions can have multiple correct answers (e.g., "ACDE")
- ✅ **Early validation**: Catches errors before computation

### Export Capabilities
- ✅ **Excel format**: Standard .xlsx files
- ✅ **Configurable filenames**: Edit `config/downloads.json`
- ✅ **Multiple reports**: Separate downloads for different analyses
- ✅ **Position mapping**: Shows question locations in each version

### User Interface
- ✅ **Clean design**: Modern, professional interface
- ✅ **Visual feedback**: Color-coded warnings and status indicators
- ✅ **Progress tracking**: Clear stepper showing workflow progress
- ✅ **Responsive**: Works on desktop, tablet, and mobile
- ✅ **Dark mode**: Automatic theme detection

## Recent Updates

### January 2026 Updates

**Help & Documentation:**
- **Help & Interpretation Guide** (Step 4): Collapsible guide explaining all psychometric metrics
  - Understanding metrics (KR-20, p_i, D_i, r_pb, DE)
  - Decision criteria cards (KEEP, REVISE, INVESTIGATE)
  - Example interpretation with detailed explanations
- **Interactive tooltips**: Hover help on all metric headers
- **Format selection guide** (Step 3): Helps users choose the right item analysis format
  - Comparison of Normal, Question Map, and Options Matrix formats
  - Links to Shuffler Tool for advanced formats
  - Quick decision helper

**Template System:**
- **Template dialog (Step 1)**: configurable synthetic exam in the grading-center layout; see "Template dialog" below
- **Fixed examples**: one small fixed student file (in the dialog) and three item analysis files (Step 3) that describe the same exam
- **Dynamic template generation**: Templates always match current codebase structure
- **Zero maintenance**: No static files to update manually
- **Configurable**: Shuffler Tool URL in config/downloads.json

**WIDE Format Support:**
- **Options Matrix format**: Full support for option-level permutation data
- **Auto-detection**: Automatically detects WIDE format CSVs
- **Permutation generation**: Auto-generates permutation from option mappings
- **Bug fix**: Corrected permutation-to-correct-answer logic for rotated options

**Additional Features:**
- **Favicon**: Professional app icon for browser tabs and bookmarks
- **Fuzzy column detection** (Step 1): Accepts flexible column names with auto-detection
- **Manual column mapping** (Step 1): UI for custom column name mapping
- **Updated solution format**: ID="0" (NEW) with backwards compatibility for ID="000000000" (OLD)

### Wizard Workflow (December 2025)
- **Complete redesign**: Replaced tab-based UI with 4-step wizard
- **State persistence**: All data saved to browser localStorage
- **Improved navigation**: Back/Next/Skip/Finish buttons with clear workflow
- **Better UX**: Progress indicator, step completion tracking

### Code Validation Enhancement (December 2025)
- **Automatic detection**: Identifies code mismatches between files
- **Interactive mapping**: User-friendly interface for code mapping
- **Critical warnings**: Clear alerts about mapping importance
- **Smart validation timing**: Maps codes before validating answers

### Visual Improvements (December 2025)
- **Yellow warnings**: Empty answers highlighted in re-grading table
- **Improved dialogs**: Professional confirmation modals (Start Over)
- **Better layouts**: Vertical answer choice stacking for narrow columns
- **Full analysis display**: Complete psychometric analysis UI with tables and accordions

### Position Mapping
- See which question number corresponds to each master question in each exam version
- Example: Master Q1 might be Q7 in Version A, Q12 in Version B
- Position info shown in both UI tables and Excel exports

### Alphanumeric Code Support
- Supports numeric codes: 1, 2, 001, 002
- Supports alphanumeric codes: V1, V2, A, B, Version-A
- Automatic detection and handling

### Configurable Settings
Settings are configurable via `config/downloads.json`:
```json
{
  "crossVersionAnalysis": {
    "masterQuestionStats": "master-question-statistics.xlsx",
    "examVersionStats": "exam-version-statistics.xlsx"
  },
  "reGrading": {
    "examDataRevised": "exam-data-regraded.xlsx",
    "studentResults": "student-grades.xlsx"
  },
  "templates": {
    "examDataTemplate": "exam-data-template.xlsx",
    "itemAnalysisNormal": "item-analysis-normal-template.csv",
    "itemAnalysisWithPermutation": "item-analysis-with-permutation-template.csv",
    "itemAnalysisWide": "item-analysis-wide-template.csv"
  },
  "externalLinks": {
    "shufflerTool": "https://shuffler.mshahrani.website"
  }
}
```
Simply edit and rebuild - no code changes needed!

## Development

### Project Structure
```
exam-grading-app/
├── app/
│   ├── layout.tsx                        # Root layout with fonts
│   ├── page.tsx                          # Main page with wizard
│   └── globals.css                       # Global styles
├── components/
│   ├── wizard/                           # Wizard workflow components
│   │   ├── exam-wizard.tsx              # Main wizard container
│   │   ├── stepper.tsx                  # Progress indicator
│   │   ├── step1-upload-student-data.tsx
│   │   ├── step2-regrading.tsx
│   │   ├── step3-upload-item-analysis.tsx
│   │   ├── step4-analysis-results.tsx
│   │   └── results/                     # Result display components
│   │       ├── cross-version-results.tsx
│   │       └── comprehensive-results.tsx
│   ├── shared/                           # Reusable components
│   │   └── file-drop-zone.tsx           # Drag-drop file upload
│   └── ui/                               # shadcn/ui components
├── contexts/
│   └── wizard-context.tsx                # Wizard state management
├── config/
│   ├── downloads.json                    # Download filename configuration
│   └── downloads.ts                      # Type-safe config loader
├── lib/
│   ├── utils.ts                          # Utility functions
│   ├── excel-utils.ts                    # Excel processing logic
│   └── template-generator.ts             # Template generation
├── types/
│   └── exam.ts                           # TypeScript types
└── public/                               # Static assets
```

### Adding New Features

1. **Add new UI components**: Use shadcn/ui CLI
```bash
npx shadcn-ui@latest add [component-name]
```

2. **Modify Excel processing**: Edit `lib/excel-utils.ts`

3. **Update types**: Edit `types/exam.ts`

4. **Add wizard steps**: Create new step component in `components/wizard/`

### State Management
The wizard uses React Context API for state management:
- **Provider**: `contexts/wizard-context.tsx`
- **localStorage**: Persists state with versioning (`kfupm_exam_wizard_v1`)
- **State structure**: See `WizardState` interface in context file

## Troubleshooting

### File Upload Issues
- **File not recognized**: Ensure Excel/CSV file has required columns
- **Large files slow**: Files >1000 students may take time to process
- **Browser freezes**: Try smaller file or newer browser

### Validation Errors
- **Code mismatch**: Use the mapping UI to match codes between files
- **Missing answers**: Check solution rows (ID="0" with Code=actual version)
- **Wrong format**: Verify CSV format matches one of the three supported formats (use format selection guide in Step 3)

### localStorage Full
- Browser localStorage has ~5-10 MB limit
- Click "Start Over" to clear stored data
- For very large datasets, process in batches

## Documentation

- **`CLAUDE.MD`**: Internal documentation for developers and Claude
- **`DistractorAnalysis.MD`**: Psychometric formulas and theory
- **`UNUSED_FILES_REPORT.md`**: Cleanup analysis from wizard refactor
- **`DOCUMENTATION_PLAN.md`**: Future documentation roadmap

## License

Developed by Dr. Nasir Abbas and Dr. Mohammed Alshahrani, Department of Mathematics, KFUPM.

## Support

For issues or questions, please contact the Department of Mathematics at KFUPM.
