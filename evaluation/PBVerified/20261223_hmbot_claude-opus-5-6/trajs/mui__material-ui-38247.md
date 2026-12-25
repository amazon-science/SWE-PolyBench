# mui__material-ui-38247

Local evaluation result: unresolved.

Submitted patch SHA-256: `45125b0c46231ec86fc562a55a2f3a55e2017cb56dcf054bb111b559d0db9255`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rniE "two-tone|material-icons|Material\+Icons|fonts.googleapis" docs packages --include=*.js --include=*.ts --include=*.tsx --include=*.md --include=*.json --exclude-dir=node_modules --exclude-dir=build --exclude-dir=.next -l | grep -v "/translations.*-..\.json" | head -60; ls docs/src/modules/sandbox
~~~

#### 2. bash

~~~
cd /testbed; for f in docs/src/modules/sandbox/*.ts*; do echo "=== $f"; cat $f; done; ls docs/data/material/components/icons; cat docs/data/material/components/icons/TwoToneIcons.*
~~~

**Result 1**

~~~
exit code 0, 1.6s
85c3c77691 [docs][base-ui] Add Tailwind & plain CSS demos for Autocomplete page (#38157)
af37eedf20 [docs][base] Add Tailwind CSS + plain CSS demo on the Input page (#38302)
91b65baaa9 [docs][base] Add Tailwind CSS + plain CSS demo on the Snackbar, Badge, Switch pages (#38425)
 M package.json
 M yarn.lock
?? custom-reporter.js
docs/translations/translations.json
docs/translations/api-docs/icon/icon.json
docs/src/route.ts
docs/src/modules/utils/replaceMarkdownLinks.test.js
docs/src/modules/utils/replaceMarkdownLinks.ts
docs/src/modules/sandbox/StackBlitz.test.js
docs/src/modules/sandbox/CodeSandbox.test.js
docs/src/modules/sandbox/CreateReactApp.ts
docs/src/modules/components/AppSearch.js
docs/data/material/getting-started/supported-components/MaterialUIComponents.js
docs/data/material/getting-started/installation/installation.md
docs/data/material/pages.ts
docs/data/material/guides/server-rendering/server-rendering.md
docs/data/material/components/material-icons/SearchIcons.js
docs/data/material/components/material-icons/material-icons-pt.md
docs/data/material/components/material-icons/material-icons.md
docs/data/material/components/material-icons/material-icons-zh.md
docs/data/material/components/typography/typography.md
docs/data/material/components/icons/TwoToneIcons.tsx
docs/data/material/components/icons/TwoToneIcons.js
docs/data/material/components/icons/icons.md
docs/data/joy/getting-started/installation/installation.md
docs/data/joy/guides/using-icon-libraries/using-icon-libraries.md
docs/scripts/updateIconSynonyms.js
docs/pages/joy-ui/getting-started/templates/sign-in-side.js
docs/pages/joy-ui/getting-started/templates/email.js
docs/pages/joy-ui/getting-started/templates/framesx-web-blocks.js
docs/pages/joy-ui/getting-started/templates/profile-dashboard.js
docs/pages/joy-ui/getting-started/templates/rental-dashboard.js
docs/pages/joy-ui/getting-started/templates/team.js
docs/pages/joy-ui/getting-started/templates/messages.js
docs/pages/joy-ui/getting-started/templates/order-dashboard.js
docs/pages/joy-ui/getting-started/templates/files.js
docs/pages/_app.js
docs/pages/base-ui.tsx
docs/pages/_document.js
docs/pages/blog/2020-q2-update.md
docs/pages/blog/august-2019-update.md
docs/pages/blog/2019.md
docs/pages/blog/mui-core-v5.md
docs/pages/material-ui/api/svg-icon.json
docs/pages/material-ui/api/icon.json
docs/pages/material-ui/material-icons.js
packages/mui-icons-material/README.md
packages/mui-icons-material/builder.md
packages/mui-icons-material/package.json
packages/mui-codemod/src/v5.0.0/theme-spacing.test/large-expected.js
packages/mui-codemod/src/v5.0.0/theme-spacing.test/large-actual.js
packages/mui-material/src/Icon/Icon.d.ts
packages/mui-material/src/Icon/Icon.test.js
packages/mui-material/src/Icon/Icon.js
packages/mui-material/src/SvgIcon/SvgIcon.d.ts
packages/api-docs-builder/utils/replaceUrl.test.js
packages/api-docs-builder/utils/replaceUrl.ts
packages/api-docs-builder/ApiBuilders/ComponentApiBuilder.ts
CodeSandbox.test.js
CodeSandbox.ts
CreateReactApp.ts
Dependencies.test.js
Dependencies.ts
FileExtension.ts
StackBlitz.test.js
StackBlitz.ts
types.ts

~~~

**Result 2**

~~~
exit code 0, 0.2s
=== docs/src/modules/sandbox/CodeSandbox.ts
// @ts-ignore
import LZString from 'lz-string';
import addHiddenInput from 'docs/src/modules/utils/addHiddenInput';
import SandboxDependencies from 'docs/src/modules/sandbox/Dependencies';
import * as CRA from 'docs/src/modules/sandbox/CreateReactApp';
import getFileExtension from 'docs/src/modules/sandbox/FileExtension';
import { DemoData, CodeVariant, CodeStyling } from 'docs/src/modules/sandbox/types';

function compress(object: any) {
  return LZString.compressToBase64(JSON.stringify(object))
    .replace(/\+/g, '-') // Convert '+' to '-'
    .replace(/\//g, '_') // Convert '/' to '_'
    .replace(/=+$/, ''); // Remove ending '='
}

function openSandbox({ files, codeVariant, initialFile }: any) {
  const extension = codeVariant === 'TS' ? '.tsx' : '.js';
  const parameters = compress({ files });

  // ref: https://codesandbox.io/docs/api/#define-api
  const form = document.createElement('form');
  form.method = 'POST';
  form.target = '_blank';
  form.action = 'https://codesandbox.io/api/v1/sandboxes/define';
  addHiddenInput(form, 'parameters', parameters);
  addHiddenInput(
    form,
    'query',
    `file=${initialFile}${initialFile.match(/(\.tsx|\.ts|\.js)$/) ? '' : extension}`,
  );
  document.body.appendChild(form);
  form.submit();
  document.body.removeChild(form);
}

const createReactApp = (demoData: DemoData) => {
  const ext = getFileExtension(demoData.codeVariant);
  const { title, githubLocation: description } = demoData;

  const files: Record<string, object> = {
    'public/index.html': {
      content: CRA.getHtml(demoData),
    },
    [`index.${ext}`]: {
      content: CRA.getRootIndex(demoData),
    },
    [`Demo.${ext}`]: {
      content: demoData.raw,
    },
    ...(demoData.codeVariant === 'TS' && {
      'tsconfig.json': {
        content: CRA.getTsconfig(),
      },
    }),
  };

  const { dependencies, devDependencies } = SandboxDependencies(demoData, {
    commitRef: process.env.PULL_REQUEST_ID ? process.env.COMMIT_REF : undefined,
  });

  files['package.json'] = {
    content: {
      description,
      dependencies,
      devDependencies,
      ...(demoData.codeVariant === 'TS' && {
        main: 'index.tsx',
        scripts: {
          start: 'react-scripts start',
        },
      }),
    },
  };

  return {
    title,
    description,
    files,
    dependencies,
    devDependencies,
    /**
     * @param {string} initialFile
     * @description should start with `/`, e.g. `/Demo.tsx`. If the extension is not provided,
     * it will be appended based on the code variant.
     */
    openSandbox: (initialFile: string = `/Demo.${ext}`) =>
      openSandbox({ files, codeVariant: demoData.codeVariant, initialFile }),
  };
};

const createJoyTemplate = (templateData: {
  title: string;
  files: Record<string, string>;
  githubLocation: string;
  codeVariant: CodeVariant;
  codeStyling?: CodeStyling;
}) => {
  const ext = getFileExtension(templateData.codeVariant);
  const { title, githubLocation: description } = templateData;

  // document.querySelector returns 'Element | null' but createRoot expects 'Element | DocumentFragment'.
  const type = templateData.codeVariant === 'TS' ? '!' : '';

  const files: Record<string, object> = {
    'public/index.html': {
      content: CRA.getHtml({
        title: templateData.title,
        language: 'en',
        codeStyling: templateData.codeStyling ?? 'MUI System',
      }),
    },
    [`index.${ext}`]: {
      content: `import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { StyledEngineProvider } from '@mui/joy/styles';
import App from './App';

ReactDOM.createRoot(document.querySelector("#root")${type}).render(
  <React.StrictMode>
    <StyledEngineProvider injectFirst>
      <App />
    </StyledEngineProvider>
  </React.StrictMode>
);`,
    },
    ...Object.entries(templateData.files).reduce(
      (prev, curr) => ({
        ...prev,
        [curr[0]]: {
          content: curr[1],
        },
      }),
      {},
    ),
    ...(templateData.codeVariant === 'TS' && {
      'tsconfig.json': {
        content: CRA.getTsconfig(),
      },
    }),
  };

  const { dependencies, devDependencies } = SandboxDependencies(
    {
      codeVariant: templateData.codeVariant,
      raw: Object.entries(templateData.files).reduce((prev, curr) => `${prev}\n${curr}`, ''),
      productId: 'joy-ui',
    },
    {
      commitRef: process.env.PULL_REQUEST_ID ? process.env.COMMIT_REF : undefined,
    },
  );

  files['package.json'] = {
    content: {
      description,
      dependencies,
      devDependencies,
      ...(templateData.codeVariant === 'TS' && {
        main: 'index.tsx',
        scripts: {
          start: 'react-scripts start',
        },
      }),
    },
  };

  return {
    title,
    files,
    dependencies,
    devDependencies,
    openSandbox: (initialFile: string = '/App') =>
      openSandbox({ files, codeVariant: templateData.codeVariant, initialFile }),
  };
};

export default {
  createReactApp,
  createJoyTemplate,
};
=== docs/src/modules/sandbox/CreateReactApp.ts
import { DemoData } from 'docs/src/modules/sandbox/types';

export const getHtml = ({
  title,
  language,
  codeStyling,
}: {
  title: string;
  language: string;
  codeStyling?: 'Tailwind' | 'MUI System';
}) => {
  return `<!DOCTYPE html>
<html lang="${language}">
  <head>
    <title>${title}</title>
    <!-- Fonts to support Material Design -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;600;700&display=swap"
    />
    <!-- Icons to support Material Design -->
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/icon?family=Material+Icons"
    />${
      codeStyling === 'Tailwind'
        ? `
    <!-- Check the Tailwind CSS's installation guide
...[4147 characters omitted]...
 *
   * @param deps - list of dependency as `name => version`
   */
  function addTypeDeps(deps: Record<string, string>): void {
    const packagesWithBundledTypes = ['date-fns', '@emotion/react', '@emotion/styled', 'dayjs'];
    const packagesWithDTPackage = Object.keys(deps)
      .filter((name) => packagesWithBundledTypes.indexOf(name) === -1)
      // All the MUI packages come with bundled types
      .filter((name) => name.indexOf('@mui/') !== 0);

    packagesWithDTPackage.forEach((name) => {
      let resolvedName = name;
      // scoped package?
      if (name.startsWith('@')) {
        // https://github.com/DefinitelyTyped/DefinitelyTyped#what-about-scoped-packages
        resolvedName = name.slice(1).replace('/', '__');
      }

      deps[`@types/${resolvedName}`] = 'latest';
    });
  }

  /**
   * @param packageName - The name of a package living inside this repository.
   * @return string - A valid version for a dependency entry in a package.json
   */
  function getMuiPackageVersion(packageName: string): string {
    if (
      commitRef === undefined ||
      process.env.SOURCE_CODE_REPO !== 'https://github.com/mui/material-ui'
    ) {
      // #default-branch-switch
      return 'latest';
    }
    const shortSha = commitRef.slice(0, 8);
    return `https://pkg.csb.dev/mui/material-ui/commit/${shortSha}/@mui/${packageName}`;
  }

  function extractDependencies(raw: string) {
    function includePeerDependencies(
      deps: Record<string, string>,
      versions: Record<string, string>,
    ): Record<string, string> {
      let newDeps: Record<string, string> = {
        ...deps,
        'react-dom': versions['react-dom'],
        react: versions.react,
        '@emotion/react': versions['@emotion/react'],
        '@emotion/styled': versions['@emotion/styled'],
      };

      if (newDeps['@mui/lab'] || newDeps['@mui/icons-material']) {
        newDeps['@mui/material'] = versions['@mui/material'];
      }

      if (newDeps['@mui/x-data-grid']) {
        newDeps['@mui/material'] = versions['@mui/material'];
      }

      // TODO: consider if this configuration could be injected in a "cleaner" way.
      if ((window as any).muiDocConfig) {
        newDeps = (window as any).muiDocConfig.csbIncludePeerDependencies(newDeps, { versions });
      }

      return newDeps;
    }
    let deps: Record<string, string> = {};
    let versions: Record<string, string> = {
      react: 'latest',
      'react-dom': 'latest',
      '@emotion/react': 'latest',
      '@emotion/styled': 'latest',
      '@mui/material': getMuiPackageVersion('material'),
      '@mui/icons-material': getMuiPackageVersion('icons-material'),
      '@mui/lab': getMuiPackageVersion('lab'),
      '@mui/styled-engine': getMuiPackageVersion('styled-engine'),
      '@mui/styles': getMuiPackageVersion('styles'),
      '@mui/system': getMuiPackageVersion('system'),
      '@mui/private-theming': getMuiPackageVersion('theming'),
      '@mui/private-classnames': getMuiPackageVersion('classnames'),
      '@mui/base': getMuiPackageVersion('base'),
      '@mui/utils': getMuiPackageVersion('utils'),
      '@mui/material-next': getMuiPackageVersion('material-next'),
      '@mui/joy': getMuiPackageVersion('joy'),
    };

    // TODO: consider if this configuration could be injected in a "cleaner" way.
    if ((window as any).muiDocConfig) {
      const muiCommitRef = process.env.PULL_REQUEST_ID ? process.env.COMMIT_REF : undefined;
      versions = (window as any).muiDocConfig.csbGetVersions(versions, { muiCommitRef });
    }

    const re = /^import\s'([^']+)'|import\s[\s\S]*?\sfrom\s+'([^']+)/gm;
    let m: RegExpExecArray | null = null;
    // eslint-disable-next-line no-cond-assign
    while ((m = re.exec(raw))) {
      const fullName = m[2] ?? m[1];
      // handle scope names
      const name =
        fullName.charAt(0) === '@' ? fullName.split('/', 2).join('/') : fullName.split('/', 1)[0];

      if (!deps[name] && !name.startsWith('.')) {
        deps[name] = versions[name] ? versions[name] : 'latest';
      }

      // e.g date-fns
      const dateAdapterMatch = fullName.match(
        /^@mui\/(lab|x-date-pickers)\/(?<adapterName>Adapter.*)/,
      ) as RegExpMatchArrayWithGroups<{ adapterName: string }>;
      if (dateAdapterMatch !== null) {
        /**
         * Mapping from the date adapter sub-packages to the npm packages they require.
         * @example `@mui/x-date-pickers/AdapterDayjs` has a peer dependency on `dayjs`.
         */
        const packageName = (
          {
            AdapterDateFns: 'date-fns',
            AdapterDateFnsJalali: 'date-fns-jalali',
            AdapterDayjs: 'dayjs',
            AdapterLuxon: 'luxon',
            AdapterMoment: 'moment',
            AdapterMomentHijri: 'moment-hijri',
            AdapterMomentJalaali: 'moment-jalaali',
          } as Record<string, string>
        )[dateAdapterMatch.groups?.adapterName || ''];
        if (packageName === undefined) {
          throw new TypeError(
            `Can't determine required npm package for adapter '${dateAdapterMatch[1]}'`,
          );
        }
        deps[packageName] = 'latest';
      }
    }

    deps = includePeerDependencies(deps, versions);

    return deps;
  }

  const dependencies = extractDependencies(demo.raw);

  if (demo.codeVariant === CODE_VARIANTS.TS) {
    addTypeDeps(dependencies);
    dependencies.typescript = 'latest';
  }

  if (!demo.productId && !dependencies['@mui/material']) {
    // The `index.js` imports StyledEngineProvider from '@mui/material', so we need to make sure we have it as a dependency
    const name = '@mui/material';
    const versions = {
      [name]: getMuiPackageVersion('material'),
    };
    dependencies[name] = versions[name] ? versions[name] : 'latest';
  }

  const devDependencies = {
    'react-scripts': 'latest',
  };

  return { dependencies, devDependencies };
}
=== docs/src/modules/sandbox/FileExtension.ts
export default function getFileExtension(codeVariant: 'TS' | 'JS') {
  if (codeVariant === 'TS') {
    return 'tsx';
  }
  if (codeVariant === 'JS') {
    return 'js';
  }
  throw new Error(`Unsupported codeVariant: ${codeVariant}`);
}
=== docs/src/modules/sandbox/StackBlitz.ts
import addHiddenInput from 'docs/src/modules/utils/addHiddenInput';
import { CODE_VARIANTS } from 'docs/src/modules/constants';
import SandboxDependencies from 'docs/src/modules/sandbox/Dependencies';
import * as CRA from 'docs/src/modules/sandbox/CreateReactApp';
import getFileExtension from 'docs/src/modules/sandbox/FileExtension';
import { DemoData } from 'docs/src/modules/sandbox/types';

const createReactApp = (demoData: DemoData) => {
  const ext = getFileExtension(demoData.codeVariant);
  const { title, githubLocation: description } = demoData;

  const files: Record<string, string> = {
    'index.html': CRA.getHtml(demoData),
    [`index.${ext}`]: CRA.getRootIndex(demoData),
    [`Demo.${ext}`]: demoData.raw,
    ...(demoData.codeVariant === 'TS' && {
      'tsconfig.json': CRA.getTsconfig(),
    }),
  };

  const { dependencies, devDependencies } = SandboxDependencies(demoData, {
    // Waiting for https://github.com/stackblitz/core/issues/437
    // commitRef: process.env.PULL_REQUEST_ID ? process.env.COMMIT_REF : undefined,
  });

  return {
    title,
    description,
    files,
    dependencies,
    devDependencies,
    openSandbox: (initialFile = `Demo.${ext}`) => {
      const extension = demoData.codeVariant === CODE_VARIANTS.TS ? '.tsx' : '.js';
      // ref: https://developer.stackblitz.com/docs/platform/post-api/
      const form = document.createElement('form');
      form.method = 'POST';
      form.target = '_blank';
      form.action = `https://stackblitz.com/run?file=${initialFile}${
        initialFile.match(/(\.tsx|\.ts|\.js)$/) ? '' : extension
      }`;
      addHiddenInput(form, 'project[template]', 'create-react-app');
      addHiddenInput(form, 'project[title]', title);
      addHiddenInput(form, 'project[description]', `# ${title}\n${description}`);
      addHiddenInput(form, 'project[dependencies]', JSON.stringify(dependencies));
      addHiddenInput(form, 'project[devDependencies]', JSON.stringify(devDependencies));
      Object.keys(files).forEach((key) => {
        const value = files[key];
        addHiddenInput(form, `project[files][${key}]`, value);
      });
      document.body.appendChild(form);
      form.submit();
      document.body.removeChild(form);
    },
  };
};

export default {
  createReactApp,
};
=== docs/src/modules/sandbox/types.ts
import type { MuiProductId } from 'docs/src/modules/utils/getProductInfoFromUrl';

export type CodeStyling = 'Tailwind' | 'MUI System';
export type CodeVariant = 'TS' | 'JS';
export interface DemoData {
  title: string;
  language: string;
  raw: string;
  codeVariant: CodeVariant;
  githubLocation: string;
  productId?: Exclude<MuiProductId, 'null'>;
  codeStyling: CodeStyling;
}
CreateSvgIcon.js
CreateSvgIcon.tsx
CreateSvgIcon.tsx.preview
FontAwesomeIcon.js
FontAwesomeIcon.tsx
FontAwesomeIcon.tsx.preview
FontAwesomeIconSize.js
FontAwesomeIconSize.tsx
FontAwesomeIconSize.tsx.preview
FontAwesomeSvgIconDemo.js
FontAwesomeSvgIconDemo.tsx
FontAwesomeSvgIconDemo.tsx.preview
Icons.js
Icons.tsx
Icons.tsx.preview
SvgIconChildren.js
SvgIconChildren.tsx
SvgIconChildren.tsx.preview
SvgIconsColor.js
SvgIconsColor.tsx
SvgIconsColor.tsx.preview
SvgIconsSize.js
SvgIconsSize.tsx
SvgIconsSize.tsx.preview
SvgMaterialIcons.js
SvgMaterialIcons.tsx
TwoToneIcons.js
TwoToneIcons.tsx
TwoToneIcons.tsx.preview
icons.md
import * as React from 'react';
import Icon from '@mui/material/Icon';

export default function TwoToneIcons() {
  return <Icon baseClassName="material-icons-two-tone">add_circle</Icon>;
}
import * as React from 'react';
import Icon from '@mui/material/Icon';

export default function TwoToneIcons() {
  return <Icon baseClassName="material-icons-two-tone">add_circle</Icon>;
}
<Icon baseClassName="material-icons-two-tone">add_circle</Icon>
~~~

#### 3. bash

~~~
cd /testbed; cat docs/src/modules/sandbox/CreateReactApp.ts docs/src/modules/sandbox/StackBlitz.test.js; cat docs/src/modules/sandbox/CodeSandbox.test.js; git log --oneline -8 -- docs/src/modules/sandbox/CreateReactApp.ts docs/src/modules/sandbox/CodeSandbox.test.js; git diff package.json
~~~

**Result 3**

~~~
exit code 0, 0.2s
import { DemoData } from 'docs/src/modules/sandbox/types';

export const getHtml = ({
  title,
  language,
  codeStyling,
}: {
  title: string;
  language: string;
  codeStyling?: 'Tailwind' | 'MUI System';
}) => {
  return `<!DOCTYPE html>
<html lang="${language}">
  <head>
    <title>${title}</title>
    <!-- Fonts to support Material Design -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;600;700&display=swap"
    />
    <!-- Icons to support Material Design -->
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/icon?family=Material+Icons"
    />${
      codeStyling === 'Tailwind'
        ? `
    <!-- Check the Tailwind CSS's installation guide for setting up tailwind: https://tailwindcss.com/docs/installation -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
      tailwind.config = {
        theme: {
          extend: {
            animation: {
              appear: 'in-right 200ms',
            },
            border: {
              3: '3px',
            },
            boxShadow: {
              'outline-purple': '0 0 0 4px rgba(192, 132, 252, 0.25)',
              'outline-purple-light': '0 0 0 4px rgba(245, 208, 254, 0.25)',
              'outline-purple-xs': '0 0 0 1px rgba(192, 132, 252, 0.25)',
              'outline-switch': '0 0 1px 8px rgba(168, 85, 247, 0.35)',
            },
            cursor: {
              inherit: 'inherit',
            },
            keyframes: {
              'in-right': {
                from: { transform: 'translateX(100%)' },
                to: { transform: 'translateX(0)' },
              },
            },
            lineHeight: {
              '5.5': '1.375rem',
            },
            maxWidth: {
              snackbar: '560px',
            },
            minHeight: {
              badge: '22px',
            },
            minWidth: {
              badge: '22px',
              listbox: '200px',
              snackbar: '300px',
              'tabs-list': '400px',
            },
          },
        },
      }
    </script>`
        : ''
    }
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>`;
};

export function getRootIndex(demoData: DemoData) {
  // document.querySelector returns 'Element | null' but createRoot expects 'Element | DocumentFragment'.
  const type = demoData.codeVariant === 'TS' ? '!' : '';

  if (demoData.productId === 'joy-ui') {
    return `import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { StyledEngineProvider, CssVarsProvider } from '@mui/joy/styles';
import Demo from './Demo';

ReactDOM.createRoot(document.querySelector("#root")${type}).render(
  <React.StrictMode>
    <StyledEngineProvider injectFirst>
      <CssVarsProvider>
        <Demo />
      </CssVarsProvider>
    </StyledEngineProvider>
  </React.StrictMode>
);`;
  }
  if (demoData.productId === 'base-ui') {
    return `import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import Demo from './Demo';

ReactDOM.createRoot(document.querySelector("#root")${type}).render(
  <React.StrictMode>
    <Demo />
  </React.StrictMode>
);`;
  }
  return `import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { StyledEngineProvider } from '@mui/material/styles';
import Demo from './Demo';

ReactDOM.createRoot(document.querySelector("#root")${type}).render(
  <React.StrictMode>
    <StyledEngineProvider injectFirst>
      <Demo />
    </StyledEngineProvider>
  </React.StrictMode>
);`;
}

export const getTsconfig = () => `{
  "compilerOptions": {
    "target": "es5",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react"
  },
  "include": [
    "src"
  ]
}
`;
import { expect } from 'chai';
import StackBlitz from './StackBlitz';

const testCase = `import * as React from 'react';
import Stack from '@mui/material/Stack';
import Button from '@mui/material/Button';

export default function BasicButtons() {
  return (
    <Stack spacing={2} direction="row">
      <Button variant="text">Text</Button>
      <Button variant="contained">Contained</Button>
      <Button variant="outlined">Outlined</Button>
    </Stack>
  );
}
`;

describe('StackBlitz', () => {
  it('generate the correct JavaScript result', () => {
    const { openSandbox, ...result } = StackBlitz.createReactApp({
      title: 'BasicButtons Material Demo',
      githubLocation:
        'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.js',
      codeVariant: 'JS',
      language: 'en',
      raw: testCase,
    });
    expect(result).to.deep.equal({
      title: 'BasicButtons Material Demo',
      description:
        'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.js',
      files: {
        'index.html': `<!DOCTYPE html>
<html lang="en">
  <head>
    <title>BasicButtons Material Demo</title>
    <!-- Fonts to support Material Design -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;600;700&display=swap"
    />
    <!-- Icons to support Material Design -->
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/icon?family=Material+Icons"
    />
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>`
...[3435 characters omitted]...
  "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react"
  },
  "include": [
    "src"
  ]
}
`,
      },
      dependencies: {
        react: 'latest',
        '@mui/material': 'latest',
        'react-dom': 'latest',
        '@emotion/react': 'latest',
        '@emotion/styled': 'latest',
        '@types/react': 'latest',
        '@types/react-dom': 'latest',
        typescript: 'latest',
      },
      devDependencies: {
        'react-scripts': 'latest',
      },
    });
  });

  it('generate the correct index.html result when Tailwind is used', () => {
    const { openSandbox, ...result } = StackBlitz.createReactApp({
      title: 'BasicButtons Material Demo',
      githubLocation:
        'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.js',
      codeVariant: 'JS',
      language: 'en',
      raw: testCase,
      codeStyling: 'Tailwind',
    });
    expect(result.files['index.html']).to.contain(
      '<script src="https://cdn.tailwindcss.com"></script>',
    );
  });
});
import { expect } from 'chai';
import CodeSandbox from './CodeSandbox';

const testCase = `import * as React from 'react';
import Stack from '@mui/material/Stack';
import Button from '@mui/material/Button';

export default function BasicButtons() {
  return (
    <Stack spacing={2} direction="row">
      <Button variant="text">Text</Button>
      <Button variant="contained">Contained</Button>
      <Button variant="outlined">Outlined</Button>
    </Stack>
  );
}
`;

describe('CodeSandbox', () => {
  it('generate the correct JavaScript result', () => {
    const result = CodeSandbox.createReactApp({
      title: 'BasicButtons Material Demo',
      githubLocation:
        'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.js',
      codeVariant: 'JS',
      language: 'en',
      raw: testCase,
    });
    expect(result.files).to.deep.equal({
      'package.json': {
        content: {
          description:
            'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.js',
          dependencies: {
            react: 'latest',
            '@mui/material': 'latest',
            'react-dom': 'latest',
            '@emotion/react': 'latest',
            '@emotion/styled': 'latest',
          },
          devDependencies: {
            'react-scripts': 'latest',
          },
        },
      },
      'public/index.html': {
        content: `<!DOCTYPE html>
<html lang="en">
  <head>
    <title>BasicButtons Material Demo</title>
    <!-- Fonts to support Material Design -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;600;700&display=swap"
    />
    <!-- Icons to support Material Design -->
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/icon?family=Material+Icons"
    />
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>`,
      },
      'Demo.js': {
        content: `import * as React from 'react';
import Stack from '@mui/material/Stack';
import Button from '@mui/material/Button';

export default function BasicButtons() {
  return (
    <Stack spacing={2} direction="row">
      <Button variant="text">Text</Button>
      <Button variant="contained">Contained</Button>
      <Button variant="outlined">Outlined</Button>
    </Stack>
  );
}
`,
      },
      'index.js': {
        content: `import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { StyledEngineProvider } from '@mui/material/styles';
import Demo from './Demo';

ReactDOM.createRoot(document.querySelector("#root")).render(
  <React.StrictMode>
    <StyledEngineProvider injectFirst>
      <Demo />
    </StyledEngineProvider>
  </React.StrictMode>
);`,
      },
    });
  });

  it('generate the correct TypeScript result', () => {
    const result = CodeSandbox.createReactApp({
      title: 'BasicButtons Material Demo',
      githubLocation:
        'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.tsx',
      codeVariant: 'TS',
      language: 'en',
      raw: testCase,
    });
    expect(result.files).to.deep.equal({
      'package.json': {
        content: {
          description:
            'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.tsx',
          dependencies: {
            react: 'latest',
            '@mui/material': 'latest',
            'react-dom': 'latest',
            '@emotion/react': 'latest',
            '@emotion/styled': 'latest',
            '@types/react': 'latest',
            '@types/react-dom': 'latest',
            typescript: 'latest',
          },
          devDependencies: {
            'react-scripts': 'latest',
          },
          main: 'index.tsx',
          scripts: {
            start: 'react-scripts start',
          },
        },
      },
      'public/index.html': {
        content: `<!DOCTYPE html>
<html lang="en">
  <head>
    <title>BasicButtons Material Demo</title>
    <!-- Fonts to support Material Design -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;600;700&display=swap"
    />
    <!-- Icons to support Material Design -->
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/icon?family=Material+Icons"
    />
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>`,
      },
      'Demo.tsx': {
        content: `import * as React from 'react';
import Stack from '@mui/material/Stack';
import Button from '@mui/material/Button';

export default function BasicButtons() {
  return (
    <Stack spacing={2} direction="row">
      <Button variant="text">Text</Button>
      <Button variant="contained">Contained</Button>
      <Button variant="outlined">Outlined</Button>
    </Stack>
  );
}
`,
      },
      'index.tsx': {
        content: `import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { StyledEngineProvider } from '@mui/material/styles';
import Demo from './Demo';

ReactDOM.createRoot(document.querySelector("#root")!).render(
  <React.StrictMode>
    <StyledEngineProvider injectFirst>
      <Demo />
    </StyledEngineProvider>
  </React.StrictMode>
);`,
      },
      'tsconfig.json': {
        content: `{
  "compilerOptions": {
    "target": "es5",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react"
  },
  "include": [
    "src"
  ]
}
`,
      },
    });
    expect(result.dependencies).to.deep.equal({
      '@emotion/react': 'latest',
      '@emotion/styled': 'latest',
      '@mui/material': 'latest',
      '@types/react': 'latest',
      '@types/react-dom': 'latest',
      react: 'latest',
      'react-dom': 'latest',
      typescript: 'latest',
    });
    expect(result.devDependencies).to.deep.equal({
      'react-scripts': 'latest',
    });
  });

  it('generate the correct index.html result when Tailwind is used', () => {
    const result = CodeSandbox.createReactApp({
      title: 'BasicButtons Material Demo',
      githubLocation:
        'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.js',
      codeVariant: 'JS',
      language: 'en',
      raw: testCase,
      codeStyling: 'Tailwind',
    });
    expect(result.files['public/index.html'].content).to.contain(
      '<script src="https://cdn.tailwindcss.com"></script>',
    );
  });
});
ddf840bf3c [docs] Use IBM Plex Sans in Tailwind CSS demos (#38464)
c2c1264a67 [docs] Improve examples (#38398)
5a762674c3 [docs][base] Add Tailwind CSS & plain CSS demo on the Tabs page (#37910)
48e600b388 [docs] Add Tailwind CSS & plain CSS demo on the table pagination page (#37937)
a4effb792d [docs][menu] Add Tailwind CSS & plain CSS demo on the Menu page (#37856)
d2e0f7cafb [docs-infra] Fix TypeScrit error in demo export (#37830)
7010ffd70c [docs][base] Add Tailwind CSS & plain CSS demo on the Snackbar page (#37812)
738624b6b2 [docs][base] Add Tailwind CSS & plain CSS demo on Badge page (#37768)
diff --git a/package.json b/package.json
index bf7b63102f..2581ad3fac 100644
--- a/package.json
+++ b/package.json
@@ -98,21 +98,24 @@
     "@testing-library/dom": "^9.3.1",
     "@testing-library/react": "^14.0.0",
     "@testing-library/user-event": "^14.4.3",
-    "@types/chai": "^4.3.5",
-    "@types/chai-dom": "^1.11.0",
+    "@types/chai": "^4.3.20",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.10.13",
-    "@types/format-util": "^1.0.2",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^11.0.1",
     "@types/jsdom": "^21.1.1",
     "@types/lodash": "^4.14.197",
     "@types/mocha": "^10.0.1",
     "@types/node": "^18.17.5",
     "@types/prettier": "^2.7.3",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^18.2.20",
+    "@types/react-dom": "^19.1.8",
     "@types/react-is": "^18.2.1",
     "@types/react-test-renderer": "^18.0.0",
-    "@types/sinon": "^10.0.16",
+    "@types/sinon": "^10.0.20",
     "@types/stylis": "^4.2.0",
+    "@types/testing-library__react": "^10.2.0",
     "@types/webpack": "^5.28.1",
     "@types/yargs": "^17.0.24",
     "@typescript-eslint/eslint-plugin": "^6.2.1",

~~~

#### 4. bash

~~~
cd /testbed; grep -rnE "two-tone|Material\+Icons|material-icons-|Two\+Tone" docs/data docs/pages docs/src packages/mui-material/src packages/mui-joy/src --include=*.js --include=*.ts --include=*.tsx --include=*.md --include=icon.json | cut -c1-260; grep -rn "getHtml\|createJoyTemplate\|sandbox/C" docs packages --include=*.js --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build -l; grep -n "Font icons\|Icon (Font" -A75 docs/data/material/components/icons/icons.md; grep -rlE "import Icon from '@mui|<Icon[ >]" docs/data docs/src docs/pages --include=*.tsx --include=*.js
~~~

**Result 4**

~~~
exit code 0, 0.5s
docs/data/material/getting-started/installation/installation.md:118:To use the [font Icon component](/material-ui/icons/#icon-font-icons) or the prebuilt SVG Material Icons (such as those found in the [icon demos](/material-ui/icons/)), you must first install
docs/data/material/getting-started/installation/installation.md:141:To use the font `Icon` component, you must first add the [Material Icons](https://fonts.google.com/icons?icon.set=Material+Icons) font.
docs/data/material/getting-started/installation/installation.md:149:  href="https://fonts.googleapis.com/icon?family=Material+Icons"
docs/data/material/components/material-icons/SearchIcons.js:147:        eventCategory: 'material-icons-theme',
docs/data/material/components/material-icons/SearchIcons.js:151:      window.gtag('event', 'material-icons-theme', {
docs/data/material/components/material-icons/material-icons-pt.md:13:O pacote npm, [@mui/icons-material](https://www.npmjs.com/package/@mui/icons-material), conta com mais de 2,000 [Ícones Material](https://fonts.google.com/icons?icon.set=Material+Icons) conv
docs/data/material/components/material-icons/material-icons.md:17:includes the 2,100+ official [Material Icons](https://fonts.google.com/icons?icon.set=Material+Icons) converted to [`SvgIcon`](/material-ui/api/svg-icon/) components.
docs/data/material/components/material-icons/material-icons-zh.md:13:The following npm package, [@mui/icons-material](https://www.npmjs.com/package/@mui/icons-material), includes the 2,000+ official [Material Icons](https://fonts.google.com/icons?icon.set=Mate
docs/data/material/components/icons/TwoToneIcons.tsx:5:  return <Icon baseClassName="material-icons-two-tone">add_circle</Icon>;
docs/data/material/components/icons/TwoToneIcons.js:5:  return <Icon baseClassName="material-icons-two-tone">add_circle</Icon>;
docs/data/material/components/icons/icons.md:218:  href="https://fonts.googleapis.com/icon?family=Material+Icons"
docs/data/material/components/icons/icons.md:227:For instance, you can display two-tone icons with Material Design:
docs/data/material/components/icons/icons.md:234:  href="https://fonts.googleapis.com/css?family=Material+Icons+Two+Tone"
docs/data/material/components/icons/icons.md:252:        baseClassName: 'material-icons-two-tone',
docs/data/material/components/icons/icons.md:259:Then, you can use the two-tone font directly:
docs/data/joy/guides/using-icon-libraries/using-icon-libraries.md:8:includes the 2,100+ official [Material Icons](https://fonts.google.com/icons?icon.set=Material+Icons) converted to [SVG Icon](/material-ui/api/svg-icon/) components.
docs/pages/_app.js:116:    'https://fonts.googleapis.com/icon?family=Material+Icons|Material+Icons+Two+Tone',
docs/src/modules/sandbox/StackBlitz.test.js:48:      href="https://fonts.googleapis.com/icon?family=Material+Icons"
docs/src/modules/sandbox/StackBlitz.test.js:123:      href="https://fonts.googleapis.com/icon?family=Material+Icons"
docs/src/modules/sandbox/CodeSandbox.test.js:61:      href="https://fonts.googleapis.com/icon?family=Material+Icons"
docs/src/modules/sandbox/CodeSandbox.test.js:150:      href="https://fonts.googleapis.com/icon?family=Material+Icons"
docs/src/modules/sandbox/CreateReactApp.ts:26:      href="https://fonts.googleapis.com/icon?family=Material+Icons"
packages/mui-material/src/Icon/Icon.d.ts:19:     * other base class that suits the icon font you're using (e.g. material-icons-rounded, fas, etc).
packages/mui-material/src/Icon/Icon.test.js:68:        <Icon data-testid="root" baseClassName="material-icons-round">
packages/mui-material/src/Icon/Icon.test.js:78:        <Icon data-testid="root" baseClassName="material-icons-round">
packages/mui-material/src/Icon/Icon.test.js:83:      expect(getByTestId('root')).to.have.class('material-icons-round');
packages/mui-material/src/Icon/Icon.js:114:   * other base class that suits the icon font you're using (e.g. material-icons-rounded, fas, etc).
docs/src/modules/sandbox/StackBlitz.ts
docs/src/modules/sandbox/CodeSandbox.ts
docs/src/modules/sandbox/CreateReactApp.ts
docs/src/modules/components/JoyThemeBuilder.tsx
docs/src/modules/components/DemoToolbar.js
docs/data/joy/getting-started/templates/TemplateCollection.js
193:## Icon (Font icons)
194-
195-The `Icon` component will display an icon from any icon font that supports ligatures.
196-As a prerequisite, you must include one, such as the
197-[Material Icons font](https://google.github.io/material-design-icons/#icon-font-for-the-web) in your project.
198-To use an icon simply wrap the icon name (font ligature) with the `Icon` component,
199-for example:
200-
201-```jsx
202-import Icon from '@mui/material/Icon';
203-
204-<Icon>star</Icon>;
205-```
206-
207-By default, an Icon will inherit the current text color.
208-Optionally, you can set the icon color using one of the theme color properties: `primary`, `secondary`, `action`, `error` & `disabled`.
209-
210-### Font Material Icons
211-
212-`Icon` will by default set the correct base class name for the Material Icons font (filled variant).
213-All you need to do is load the font, for instance, via Google Web Fonts:
214-
215-```html
216-<link
217-  rel="stylesheet"
218-  href="https://fonts.googleapis.com/icon?family=Material+Icons"
219-/>
220-```
221-
222-{{"demo": "Icons.js"}}
223-
224-### Custom font
225-
226-For other fonts, you can customize the baseline class name using the `baseClassName` prop.
227-For instance, you can display two-tone icons with Material Design:
228-
229-```jsx
230-import Icon from '@mui/material/Icon';
231-
232-<link
233-  rel="stylesheet"
234-  href="https://fonts.googleapis.com/css?family=Material+Icons+Two+Tone"
235-  // Import the two tones MD variant                           ^^^^^^^^
236-/>;
237-```
238-
239-{{"demo": "TwoToneIcons.js"}}
240-
241-#### Global base class name
242-
243-Modifying the `baseClassName` prop for each component usage is repetitive.
244-You can change the default prop globally with the theme
245-
246-```js
247-const theme = createTheme({
248-  components: {
249-    MuiIcon: {
250-      defaultProps: {
251-        // Replace the `material-icons` default value.
252-        baseClassName: 'material-icons-two-tone',
253-      },
254-    },
255-  },
256-});
257-```
258-
259-Then, you can use the two-tone font directly:
260-
261-```jsx
262-<Icon>add_circle</Icon>
263-```
264-
265-### Font Awesome
266-
267-[Font Awesome](https://fontawesome.com/icons) can be used with the `Icon` component as follows:
268-
docs/data/material/guides/composition/Composition.tsx
docs/data/material/guides/composition/Composition.js
docs/data/material/components/icons/FontAwesomeIcon.tsx
docs/data/material/components/icons/TwoToneIcons.tsx
docs/data/material/components/icons/Icons.tsx
docs/data/material/components/icons/FontAwesomeIconSize.js
docs/data/material/components/icons/FontAwesomeIcon.js
docs/data/material/components/icons/FontAwesomeIconSize.tsx
docs/data/material/components/icons/Icons.js
docs/data/material/components/icons/TwoToneIcons.js

~~~

**Solver note**

~~~
The sandbox HTML loads only the `Material+Icons` font, while the docs site also loads `Material+Icons+Two+Tone`, which explains the missing icons. I'm writing the tests next, after checking how the callers pass the source.


~~~

#### 5. bash

~~~
cd /testbed; sed -n 105,125p docs/pages/_app.js; grep -n "raw\|sandbox" docs/src/modules/components/DemoToolbar.js | head -40; grep -n -A12 "createReactApp\|createJoyTemplate" docs/src/modules/components/JoyThemeBuilder.tsx docs/data/joy/getting-started/templates/TemplateCollection.js; tail -22 docs/src/modules/sandbox/StackBlitz.test.js; grep -n '"test:unit\|"typescript\|"prettier' package.json docs/package.json; grep -rnoE "material-icons-(outlined|round|sharp)\b" docs/data docs/pages packages/*/src | head
~~~

**Result 5**

~~~
exit code 0, 0.2s

let dependenciesLoaded = false;

function loadDependencies() {
  if (dependenciesLoaded) {
    return;
  }

  dependenciesLoaded = true;

  loadCSS(
    'https://fonts.googleapis.com/icon?family=Material+Icons|Material+Icons+Two+Tone',
    document.querySelector('#material-icon-font'),
  );
}

if (typeof window !== 'undefined' && process.env.NODE_ENV === 'production') {
  // eslint-disable-next-line no-console
  console.log(
    `%c

31:import codeSandbox from '../sandbox/CodeSandbox';
32:import stackBlitz from '../sandbox/StackBlitz';
316:  const hasTSVariant = demo.rawTS;
346:      await copy(demoData.raw);
572:              <DemoTooltip title={t('codesandbox')} placement="bottom">
576:                  data-ga-event-action="codesandbox"
docs/src/modules/components/JoyThemeBuilder.tsx:1310:                  .createJoyTemplate({
docs/src/modules/components/JoyThemeBuilder.tsx-1311-                    ...item,
docs/src/modules/components/JoyThemeBuilder.tsx-1312-                    files: newFiles,
docs/src/modules/components/JoyThemeBuilder.tsx-1313-                    githubLocation: '',
docs/src/modules/components/JoyThemeBuilder.tsx-1314-                    title: `Joy UI - Custom theme`,
docs/src/modules/components/JoyThemeBuilder.tsx-1315-                    codeVariant: 'TS',
docs/src/modules/components/JoyThemeBuilder.tsx-1316-                  })
docs/src/modules/components/JoyThemeBuilder.tsx-1317-                  .openSandbox();
docs/src/modules/components/JoyThemeBuilder.tsx-1318-              }}
docs/src/modules/components/JoyThemeBuilder.tsx-1319-              endDecorator={<ArrowOutwardIcon sx={{ color: 'inherit', opacity: 0.72 }} />}
docs/src/modules/components/JoyThemeBuilder.tsx-1320-            >
docs/src/modules/components/JoyThemeBuilder.tsx-1321-              {startCase(name)}
docs/src/modules/components/JoyThemeBuilder.tsx-1322-            </Link>
--
docs/src/modules/components/JoyThemeBuilder.tsx:1386:                    .createJoyTemplate({
docs/src/modules/components/JoyThemeBuilder.tsx-1387-                      ...result,
docs/src/modules/components/JoyThemeBuilder.tsx-1388-                      codeVariant: 'TS',
docs/src/modules/components/JoyThemeBuilder.tsx-1389-                      githubLocation: '',
docs/src/modules/components/JoyThemeBuilder.tsx-1390-                      title: `Joy UI - Minimal template`,
docs/src/modules/components/JoyThemeBuilder.tsx-1391-                    })
docs/src/modules/components/JoyThemeBuilder.tsx-1392-                    .openSandbox();
docs/src/modules/components/JoyThemeBuilder.tsx-1393-                }}
docs/src/modules/components/JoyThemeBuilder.tsx-1394-                endDecorator={<ArrowOutwardIcon />}
docs/src/modules/components/JoyThemeBuilder.tsx-1395-              >
docs/src/modules/components/JoyThemeBuilder.tsx-1396-                Minimal template
docs/src/modules/components/JoyThemeBuilder.tsx-1397-              </Link>
docs/src/modules/components/JoyThemeBuilder.tsx-1398-              <Typography textColor="text.tertiary">Build your next project with Joy!</Typography>
--
docs/data/joy/getting-started/templates/TemplateCollection.js:240:                      .createJoyTemplate({
docs/data/joy/getting-started/templates/TemplateCollection.js-241-                        ...item,
docs/data/joy/getting-started/templates/TemplateCollection.js-242-                        title: `${startCase(name)} Template - Joy UI`,
docs/data/joy/getting-started/templates/TemplateCollection.js-243-                        githubLocation: `${process.env.SOURCE_CODE_REPO}/blob/v${
docs/data/joy/getting-started/templates/TemplateCollection.js-244-                          process.env.LIB_VERSION
docs/data/joy/getting-started/templates/TemplateCollection.js-245-                        }/docs/data/joy/templates/${name}/App.${
docs/data/joy/getting-started/templates/TemplateCollection.js-246-                          item.codeVariant === 'TS' ? 'tsx' : 'js'
docs/data/joy/getting-started/templates/TemplateCollection.js-247-                        }`,
docs/data/joy/getting-started/templates/TemplateCollection.js-248-                      })
docs/data/joy/getting-started/templates/TemplateCollection.js-249-                      .openSandbox()
docs/data/joy/getting-started/templates/TemplateCollection.js-250-                  }
docs/data/joy/getting-started/templates/TemplateCollection.js-251-                >
docs/data/joy/getting-started/templates/TemplateCollection.js-252-                  <SvgIcon viewBox="0 0 1080 1080">
      },
      devDependencies: {
        'react-scripts': 'latest',
      },
    });
  });

  it('generate the correct index.html result when Tailwind is used', () => {
    const { openSandbox, ...result } = StackBlitz.createReactApp({
      title: 'BasicButtons Material Demo',
      githubLocation:
        'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/buttons/BasicButtons.js',
      codeVariant: 'JS',
      language: 'en',
      raw: testCase,
      codeStyling: 'Tailwind',
    });
    expect(result.files['index.html']).to.contain(
      '<script src="https://cdn.tailwindcss.com"></script>',
    );
  });
});
package.json:43:    "prettier": "pretty-quick --ignore-path .eslintignore",
package.json:44:    "prettier:all": "prettier --write . --ignore-path .eslintignore",
package.json:68:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:70:    "typescript": "lerna run --no-bail --parallel typescript",
package.json:71:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript",
package.json:178:    "prettier": "^2.8.8",
package.json:207:    "typescript": "^5.1.6",
docs/package.json:17:    "typescript": "tsc -p tsconfig.json && tsc -p scripts/tsconfig.json",
docs/package.json:18:    "typescript:transpile": "echo 'Use `yarn docs:typescript:formatted'` instead && exit 1",
docs/package.json:19:    "typescript:transpile:dev": "echo 'Use `yarn docs:typescript'` instead && exit 1",
packages/mui-material/src/Icon/Icon.test.js:68:material-icons-round
packages/mui-material/src/Icon/Icon.test.js:78:material-icons-round
packages/mui-material/src/Icon/Icon.test.js:83:material-icons-round

~~~

#### 6. edit

~~~
{
 "path": "docs/src/modules/sandbox/StackBlitz.test.js",
 "old": "    expect(result.files['index.html']).to.contain(\n      '<script src=\"https://cdn.tailwindcss.com\"></script>',\n    );\n  });\n",
 "new": "    expect(result.files['index.html']).to.contain(\n      '<script src=\"https://cdn.tailwindcss.com\"></script>',\n    );\n  });\n\n  it('should load the two-tone icon font when the demo uses it', () => {\n    const { files } = StackBlitz.createReactApp({\n      title: 'TwoToneIcons Material Demo',\n      githubLocation:\n        'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/icons/TwoToneIcons.js',\n      codeVariant: 'JS',\n      language: 'en',\n      raw: `import * as React from 'react';\nimport Icon from '@mui/material/Icon';\n\nexport default function TwoToneIcons() {\n  return <Icon baseClassName=\"material-icons-two-tone\">add_circle</Icon>;\n}\n`,\n    });\n    expect(files['index.html']).to.contain(\n      'href=\"https://fonts.googleapis.com/icon?family=Material+Icons|Material+Icons+Two+Tone\"',\n    );\n  });\n"
}
~~~

**Result 6**

~~~
Edited docs/src/modules/sandbox/StackBlitz.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "docs/src/modules/sandbox/CodeSandbox.test.js",
 "old": "    expect(result.files['public/index.html'].content).to.contain(\n      '<script src=\"https://cdn.tailwindcss.com\"></script>',\n    );\n  });\n",
 "new": "    expect(result.files['public/index.html'].content).to.contain(\n      '<script src=\"https://cdn.tailwindcss.com\"></script>',\n    );\n  });\n\n  describe('Material Icons fonts', () => {\n    const getHtml = (raw, codeVariant = 'JS') =>\n      CodeSandbox.createReactApp({\n        title: 'TwoToneIcons Material Demo',\n        githubLocation:\n          'https://github.com/mui/material-ui/blob/v5.7.0/docs/data/material/components/icons/TwoToneIcons.js',\n        codeVariant,\n        language: 'en',\n        raw,\n      }).files['public/index.html'].content;\n\n    ['JS', 'TS'].forEach((codeVariant) => {\n      it(`should load the two-tone font when the ${codeVariant} demo uses it`, () => {\n        const html = getHtml(\n          `import * as React from 'react';\nimport Icon from '@mui/material/Icon';\n\nexport default function TwoToneIcons() {\n  return <Icon baseClassName=\"material-icons-two-tone\">add_circle</Icon>;\n}\n`,\n          codeVariant,\n        );\n        expect(html).to.contain(\n          'href=\"https://fonts.googleapis.com/icon?family=Material+Icons|Material+Icons+Two+Tone\"',\n        );\n      });\n    });\n\n    [\n      ['material-icons-outlined', 'Material+Icons+Outlined'],\n      ['material-icons-round', 'Material+Icons+Round'],\n      ['material-icons-sharp', 'Material+Icons+Sharp'],\n    ].forEach(([className, family]) => {\n      it(`should load ${family} for ${className}`, () => {\n        expect(getHtml(`<Icon baseClassName=\"${className}\">add_circle</Icon>`)).to.contain(\n          `href=\"https://fonts.googleapis.com/icon?family=Material+Icons|${family}\"`,\n        );\n      });\n    });\n\n    it('should load each font once', () => {\n      const html = getHtml(`<React.Fragment>\n  <Icon>add_circle</Icon>\n  <Icon baseClassName=\"material-icons-two-tone\">add_circle</Icon>\n  <Icon baseClassName=\"material-icons-two-tone\">star</Icon>\n  <Icon baseClassName=\"material-icons-sharp\">star</Icon>\n</React.Fragment>`);\n      expect(html).to.contain(\n        'href=\"https://fonts.googleapis.com/icon?family=Material+Icons|Material+Icons+Two+Tone|Material+Icons+Sharp\"',\n      );\n    });\n\n    it('should only load the default font when no variant is used', () => {\n      ['', '<Icon>add_circle</Icon>', '<a href=\"/material-ui/material-icons-theme/\" />'].forEach(\n        (raw) => {\n          expect(getHtml(raw)).to.contain(\n            'href=\"https://fonts.googleapis.com/icon?family=Material+Icons\"',\n          );\n        },\n      );\n    });\n\n    it('should load the two-tone font when a file of a Joy template uses it', () => {\n      const { files } = CodeSandbox.createJoyTemplate({\n        title: 'Template',\n        githubLocation: 'https://github.com/mui/material-ui',\n        codeVariant: 'TS',\n        files: {\n          'App.tsx': `import AddIcon from './AddIcon';`,\n          'AddIcon.tsx': `<i className=\"material-icons-two-tone\">add_circle</i>`,\n        },\n      });\n      expect(files['public/index.html'].content).to.contain(\n        'href=\"https://fonts.googleapis.com/icon?family=Material+Icons|Material+Icons+Two+Tone\"',\n      );\n    });\n  });\n"
}
~~~

**Result 7**

~~~
Edited docs/src/modules/sandbox/CodeSandbox.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha 'docs/src/modules/sandbox/*.test.js' 2>&1 | grep -v \"^\\s*at \" | head -70",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 0, 3.7s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  ...!!!!!!.!...............!

  19 passing (43ms)
  8 failing

  1) CodeSandbox
       Material Icons fonts
         should load the two-tone font when the JS demo uses it:
     AssertionError: expected '<!DOCTYPE html>\n<html lang="en">\n  …' to include 'href="https://fonts.googleapis.com/ic…'

  2) CodeSandbox
       Material Icons fonts
         should load the two-tone font when the TS demo uses it:
     AssertionError: expected '<!DOCTYPE html>\n<html lang="en">\n  …' to include 'href="https://fonts.googleapis.com/ic…'

  3) CodeSandbox
       Material Icons fonts
         should load Material+Icons+Outlined for material-icons-outlined:
     AssertionError: expected '<!DOCTYPE html>\n<html lang="en">\n  …' to include 'href="https://fonts.googleapis.com/ic…'

  4) CodeSandbox
       Material Icons fonts
         should load Material+Icons+Round for material-icons-round:
     AssertionError: expected '<!DOCTYPE html>\n<html lang="en">\n  …' to include 'href="https://fonts.googleapis.com/ic…'

  5) CodeSandbox
       Material Icons fonts
         should load Material+Icons+Sharp for material-icons-sharp:
     AssertionError: expected '<!DOCTYPE html>\n<html lang="en">\n  …' to include 'href="https://fonts.googleapis.com/ic…'

  6) CodeSandbox
       Material Icons fonts
         should load each font once:
     AssertionError: expected '<!DOCTYPE html>\n<html lang="en">\n  …' to include 'href="https://fonts.googleapis.com/ic…'

  7) CodeSandbox
       Material Icons fonts
         should load the two-tone font when a file of a Joy template uses it:
     AssertionError: expected '<!DOCTYPE html>\n<html lang="en">\n  …' to include 'href="https://fonts.googleapis.com/ic…'

  8) StackBlitz
       should load the two-tone icon font when the demo uses it:
     AssertionError: expected '<!DOCTYPE html>\n<html lang="en">\n  …' to include 'href="https://fonts.googleapis.com/ic…'




~~~

**Assistant**

~~~
These fail for the reason given in the issue, so now I'll fix the source.
~~~

#### 9. edit

~~~
{
 "path": "docs/src/modules/sandbox/CreateReactApp.ts",
 "old": "export const getHtml = ({\n  title,\n  language,\n  codeStyling,\n}: {\n  title: string;\n  language: string;\n  codeStyling?: 'Tailwind' | 'MUI System';\n}) => {\n  return",
 "new": "/**\n * Maps the base class name of the Material Icons variants to their Google Fonts family.\n * The filled variant (`material-icons`) is the default of the `Icon` component, it's always loaded.\n */\nconst MATERIAL_ICONS_VARIANTS: Record<string, string> = {\n  'material-icons-outlined': 'Material+Icons+Outlined',\n  'material-icons-round': 'Material+Icons+Round',\n  'material-icons-sharp': 'Material+Icons+Sharp',\n  'material-icons-two-tone': 'Material+Icons+Two+Tone',\n};\n\nfunction getMaterialIconsFamilies(raw: string = '') {\n  const families = (raw.match(/\\bmaterial-icons-[a-z-]+/g) ?? [])\n    .map((className) => MATERIAL_ICONS_VARIANTS[className])\n    .filter(Boolean);\n\n  return Array.from(new Set(['Material+Icons', ...families])).join('|');\n}\n\nexport const getHtml = ({\n  title,\n  language,\n  codeStyling,\n  raw,\n}: {\n  title: string;\n  language: string;\n  codeStyling?: 'Tailwind' | 'MUI System';\n  /**\n   * The source of the demo, used to load the icon fonts that it needs.\n   */\n  raw?: string;\n}) => {\n  return"
}
~~~

**Result 9**

~~~
Edited docs/src/modules/sandbox/CreateReactApp.ts (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "docs/src/modules/sandbox/CreateReactApp.ts",
 "old": "icon?family=Material+Icons\"",
 "new": "icon?family=${getMaterialIconsFamilies(raw)}\""
}
~~~

**Result 10**

~~~
Edited docs/src/modules/sandbox/CreateReactApp.ts (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "docs/src/modules/sandbox/CodeSandbox.ts",
 "old": "  const type = templateData.codeVariant === 'TS' ? '!' : '';\n",
 "new": "  const type = templateData.codeVariant === 'TS' ? '!' : '';\n\n  const raw = Object.entries(templateData.files).reduce((prev, curr) => `${prev}\\n${curr}`, '');\n"
}
~~~

**Result 11**

~~~
Edited docs/src/modules/sandbox/CodeSandbox.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "docs/src/modules/sandbox/CodeSandbox.ts",
 "old": "        codeStyling: templateData.codeStyling ?? 'MUI System',\n",
 "new": "        codeStyling: templateData.codeStyling ?? 'MUI System',\n        raw,\n"
}
~~~

**Result 12**

~~~
Edited docs/src/modules/sandbox/CodeSandbox.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "docs/src/modules/sandbox/CodeSandbox.ts",
 "old": "      raw: Object.entries(templateData.files).reduce((prev, curr) => `${prev}\\n${curr}`, ''),\n",
 "new": "      raw,\n"
}
~~~

**Result 13**

~~~
Edited docs/src/modules/sandbox/CodeSandbox.ts (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha 'docs/src/modules/sandbox/*.test.js' 2>&1 | grep -v \"^\\s*at \" | tail -30; npx prettier --check docs/src/modules/sandbox/*; npx eslint --ext .ts,.js docs/src/modules/sandbox; (cd docs && npx tsc -p tsconfig.json --noEmit 2>&1 | grep -c \"error TS\"; npx tsc -p tsconfig.json --noEmit | grep modules/sandbox); git diff --stat",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
exit code 0, 74.4s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  ...........................

  27 passing (74ms)

Checking formatting...
All matched files use Prettier code style!
3
 docs/src/modules/sandbox/CodeSandbox.test.js |    79 +
 docs/src/modules/sandbox/CodeSandbox.ts      |     5 +-
 docs/src/modules/sandbox/CreateReactApp.ts   |    26 +-
 docs/src/modules/sandbox/StackBlitz.test.js  |    20 +
 package.json                                 |    11 +-
 yarn.lock                                    | 30490 +++++++++++++------------
 6 files changed, 16159 insertions(+), 14472 deletions(-)

~~~

#### 15. bash

~~~
{
 "command": "cd /testbed/docs; npx tsc -p tsconfig.json --noEmit | grep \"error TS\"",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 11.4s
../test/utils/createMount.tsx(88,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.
../test/utils/createMount.tsx(106,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.
../test/utils/createMount.tsx(112,7): error TS2769: No overload matches this call.

~~~

**Assistant**

~~~
The two-tone `<Icon>` demo should now show the icon instead of "ad" when opened in CodeSandbox or StackBlitz. I couldn't open a real sandbox without network access, so I checked the HTML we generate for it instead. All 27 tests in the sandbox folder pass, and Prettier and ESLint are clean.

**Cause:** the docs site loads both the `Material Icons` and `Material Icons Two Tone` fonts, but the exported sandbox's `index.html` only loaded the first. Without the two-tone font, the browser showed the clipped text "add_circle".

**Fix:**
- **Font loading (`CreateReactApp.ts`):** `getHtml` now looks at the demo's source and adds the font for each Material Icons variant it uses: two-tone, outlined, round or sharp. The two-tone demo now loads `Material+Icons|Material+Icons+Two+Tone`, the same as the docs site. Demos that use no variant get exactly the same HTML as before.
- **Joy templates (`CodeSandbox.ts`):** these build their sandbox separately, so they now pass their source along and get the same behaviour.

I added tests for the issue's example in both sandboxes, the other variants, repeated and mixed use, demos with no variant, and Joy templates.

Type-checking the docs package reports three errors, all in `test/utils/createMount.tsx`, which I didn't touch. They concern the installed `@types/react-dom`; none are in the sandbox code.

I left the issue's side question about an `icon` prop instead of a child string alone, since that would be a public API change.
~~~

Session completed.
