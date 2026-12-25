# angular__angular-37561

Local evaluation result: resolved.

Submitted patch SHA-256: `1dd9d252b81d9abe74a7c1c3508ff5b6f8f5ca259833eb75037090d19aa595db`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rn "getInheritedFactory\|getFactoryOf" packages --include=*.ts -l; cat packages/core/src/render3/definition_factory.ts packages/core/src/di/jit/injectable.ts; grep -n "getInheritedFactory" -B12 -A40 packages/core/src/render3/di.ts
~~~

#### 2. bash

~~~
grep -rn "ngFactoryDef\|NG_FACTORY_DEF\|ɵfac\b" packages/core/src packages/compiler/src --include=*.ts | head -60; grep -n "nherit" packages/core/test/acceptance/di_spec.ts packages/core/test/render3/*.ts packages/core/test/acceptance/inherit_definition_feature_spec.ts packages/core/test/render3/ivy/*.ts| head -60
~~~

**Result 1**

~~~
exit code 0, 5.1s
f7997256fc release: cut the v9.1.11 release
dc9da17f37 Revert "fix(elements): fire custom element output events during component initialization"
99c41d6db0 release: cut the v9.1.10 release
packages/compiler-cli/test/ngtsc/ngtsc_spec.ts
packages/compiler/src/render3/r3_identifiers.ts
packages/compiler/src/render3/r3_factory.ts
packages/core/src/core_render3_private_export.ts
packages/core/src/di/jit/environment.ts
packages/core/src/render3/index.ts
packages/core/src/render3/jit/environment.ts
packages/core/src/render3/di.ts
packages/core/test/render3/pipe_spec.ts
/bin/cat: packages/core/src/render3/definition_factory.ts: No such file or directory
/**
 * @license
 * Copyright Google Inc. All Rights Reserved.
 *
 * Use of this source code is governed by an MIT-style license that can be
 * found in the LICENSE file at https://angular.io/license
 */

import {getCompilerFacade, R3InjectableMetadataFacade} from '../../compiler/compiler_facade';
import {Type} from '../../interface/type';
import {NG_FACTORY_DEF} from '../../render3/fields';
import {getClosureSafeProperty} from '../../util/property';
import {resolveForwardRef} from '../forward_ref';
import {Injectable} from '../injectable';
import {NG_PROV_DEF, NG_PROV_DEF_FALLBACK} from '../interface/defs';
import {ClassSansProvider, ExistingSansProvider, FactorySansProvider, ValueProvider, ValueSansProvider} from '../interface/provider';

import {angularCoreDiEnv} from './environment';
import {convertDependencies, reflectDependencies} from './util';



/**
 * Compile an Angular injectable according to its `Injectable` metadata, and patch the resulting
 * injectable def (`ɵprov`) onto the injectable type.
 */
export function compileInjectable(type: Type<any>, srcMeta?: Injectable): void {
  let ngInjectableDef: any = null;
  let ngFactoryDef: any = null;

  // if NG_PROV_DEF is already defined on this class then don't overwrite it
  if (!type.hasOwnProperty(NG_PROV_DEF)) {
    Object.defineProperty(type, NG_PROV_DEF, {
      get: () => {
        if (ngInjectableDef === null) {
          ngInjectableDef = getCompilerFacade().compileInjectable(
              angularCoreDiEnv, `ng:///${type.name}/ɵprov.js`,
              getInjectableMetadata(type, srcMeta));
        }
        return ngInjectableDef;
      },
    });

    // On IE10 properties defined via `defineProperty` won't be inherited by child classes,
    // which will break inheriting the injectable definition from a grandparent through an
    // undecorated parent class. We work around it by defining a method which should be used
    // as a fallback. This should only be a problem in JIT mode, because in AOT TypeScript
    // seems to have a workaround for static properties. When inheriting from an undecorated
    // parent is no longer supported in v10, this can safely be removed.
    if (!type.hasOwnProperty(NG_PROV_DEF_FALLBACK)) {
      (type as any)[NG_PROV_DEF_FALLBACK] = () => (type as any)[NG_PROV_DEF];
    }
  }

  // if NG_FACTORY_DEF is already defined on this class then don't overwrite it
  if (!type.hasOwnProperty(NG_FACTORY_DEF)) {
    Object.defineProperty(type, NG_FACTORY_DEF, {
      get: () => {
        if (ngFactoryDef === null) {
          const metadata = getInjectableMetadata(type, srcMeta);
          const compiler = getCompilerFacade();
          ngFactoryDef = compiler.compileFactory(angularCoreDiEnv, `ng:///${type.name}/ɵfac.js`, {
            name: metadata.name,
            type: metadata.type,
            typeArgumentCount: metadata.typeArgumentCount,
            deps: reflectDependencies(type),
            injectFn: 'inject',
            target: compiler.R3FactoryTarget.Injectable
          });
        }
        return ngFactoryDef;
      },
      // Leave this configurable so that the factories from directives or pipes can take precedence.
      configurable: true
    });
  }
}

type UseClassProvider = Injectable&ClassSansProvider&{deps?: any[]};

const USE_VALUE =
    getClosureSafeProperty<ValueProvider>({provide: String, useValue: getClosureSafeProperty});

function isUseClassProvider(meta: Injectable): meta is UseClassProvider {
  return (meta as UseClassProvider).useClass !== undefined;
}

function isUseValueProvider(meta: Injectable): meta is Injectable&ValueSansProvider {
  return USE_VALUE in meta;
}

function isUseFactoryProvider(meta: Injectable): meta is Injectable&FactorySansProvider {
  return (meta as FactorySansProvider).useFactory !== undefined;
}

function isUseExistingProvider(meta: Injectable): meta is Injectable&ExistingSansProvider {
  return (meta as ExistingSansProvider).useExisting !== undefined;
}

function getInjectableMetadata(type: Type<any>, srcMeta?: Injectable): R3InjectableMetadataFacade {
  // Allow the compilation of a class with a `@Injectable()` decorator without parameters
  const meta: Injectable = srcMeta || {providedIn: null};
  const compilerMeta: R3InjectableMetadataFacade = {
    name: type.name,
    type: type,
    typeArgumentCount: 0,
    providedIn: meta.providedIn,
    userDeps: undefined,
  };
  if ((isUseClassProvider(meta) || isUseFactoryProvider(meta)) && meta.deps !== undefined) {
    compilerMeta.userDeps = convertDependencies(meta.deps);
  }
  if (isUseClassProvider(meta)) {
    // The user explicitly specified useClass, and may or may not have provided deps.
    compilerMeta.useClass = resolveForwardRef(meta.useClass);
  } else if (isUseValueProvider(meta)) {
    // The user explicitly specified useValue.
    compilerMeta.useValue = resolveForwardRef(meta.useValue);
  } else if (isUseFactoryProvider(meta)) {
    // The user explicitly specified useFactory.
    compilerMeta.useFactory = meta.useFactory;
  } else if (isUseExistingProvider(meta)) {
    // The user explicitly specified useExisting.
    compilerMeta.useExisting = resolveForwardRef(meta.useExisting);
  }
  return compilerMeta;
}
646-
647-  let factory = getFactoryDef<T>(typeAny);
648-  if (factory === null) {
649-    const injectorDef = getInjectorDef<T>(typeAny);
650-    factory = injectorDef && injectorDef.factory;
651-  }
652-  return factory || null;
653-}
654-
655-/**
656- * @codeGenApi
657- */
658:export function ɵɵgetInheritedFactory<T>(type: Type<any>): (type: Type<T>) => T {
659-  return noSideEffects(() => {
660-    const proto = Object.getPrototypeOf(type.prototype).constructor as Type<any>;
661-    const factory = (proto as any)[NG_FACTORY_DEF] || ɵɵgetFactoryOf<T>(proto);
662-    if (factory !== null) {
663-      return factory;
664-    } else {
665-      // There is no factory defined. Either this was improper usage of inheritance
666-      // (no Angular decorator on the superclass) or there is no constructor at all
667-      // in the inheritance chain. Since the two cases cannot be distinguished, the
668-      // latter has to be assumed.
669-      return (t) => new t();
670-    }
671-  });
672-}

~~~

**Result 2**

~~~
exit code 0, 0.7s
packages/core/src/di/jit/injectable.ts:11:import {NG_FACTORY_DEF} from '../../render3/fields';
packages/core/src/di/jit/injectable.ts:29:  let ngFactoryDef: any = null;
packages/core/src/di/jit/injectable.ts:55:  // if NG_FACTORY_DEF is already defined on this class then don't overwrite it
packages/core/src/di/jit/injectable.ts:56:  if (!type.hasOwnProperty(NG_FACTORY_DEF)) {
packages/core/src/di/jit/injectable.ts:57:    Object.defineProperty(type, NG_FACTORY_DEF, {
packages/core/src/di/jit/injectable.ts:59:        if (ngFactoryDef === null) {
packages/core/src/di/jit/injectable.ts:62:          ngFactoryDef = compiler.compileFactory(angularCoreDiEnv, `ng:///${type.name}/ɵfac.js`, {
packages/core/src/di/jit/injectable.ts:71:        return ngFactoryDef;
packages/core/src/render3/definition.ts:19:import {NG_COMP_DEF, NG_DIR_DEF, NG_FACTORY_DEF, NG_LOC_ID_DEF, NG_MOD_DEF, NG_PIPE_DEF} from './fields';
packages/core/src/render3/definition.ts:753:  const hasFactoryDef = type.hasOwnProperty(NG_FACTORY_DEF);
packages/core/src/render3/definition.ts:755:    throw new Error(`Type ${stringify(type)} does not have 'ɵfac' property.`);
packages/core/src/render3/definition.ts:757:  return hasFactoryDef ? type[NG_FACTORY_DEF] : null;
packages/core/src/render3/jit/pipe.ts:13:import {NG_FACTORY_DEF, NG_PIPE_DEF} from '../fields';
packages/core/src/render3/jit/pipe.ts:19:  let ngFactoryDef: any = null;
packages/core/src/render3/jit/pipe.ts:21:  Object.defineProperty(type, NG_FACTORY_DEF, {
packages/core/src/render3/jit/pipe.ts:23:      if (ngFactoryDef === null) {
packages/core/src/render3/jit/pipe.ts:26:        ngFactoryDef = compiler.compileFactory(
packages/core/src/render3/jit/pipe.ts:27:            angularCoreEnv, `ng:///${metadata.name}/ɵfac.js`,
packages/core/src/render3/jit/pipe.ts:30:      return ngFactoryDef;
packages/core/src/render3/jit/directive.ts:21:import {NG_COMP_DEF, NG_DIR_DEF, NG_FACTORY_DEF} from '../fields';
packages/core/src/render3/jit/directive.ts:51:  // that we need to create the ngFactoryDef. We're avoiding using the component metadata
packages/core/src/render3/jit/directive.ts:185:  let ngFactoryDef: any = null;
packages/core/src/render3/jit/directive.ts:187:  Object.defineProperty(type, NG_FACTORY_DEF, {
packages/core/src/render3/jit/directive.ts:189:      if (ngFactoryDef === null) {
packages/core/src/render3/jit/directive.ts:192:        ngFactoryDef = compiler.compileFactory(angularCoreEnv, `ng:///${type.name}/ɵfac.js`, {
packages/core/src/render3/jit/directive.ts:198:      return ngFactoryDef;
packages/core/src/render3/di.ts:21:import {NG_ELEMENT_ID, NG_FACTORY_DEF} from './fields';
packages/core/src/render3/di.ts:661:    const factory = (proto as any)[NG_FACTORY_DEF] || ɵɵgetFactoryOf<T>(proto);
packages/core/src/render3/fields.ts:16:export const NG_FACTORY_DEF = getClosureSafeProperty({ɵfac: getClosureSafeProperty});
packages/core/src/render3/interfaces/definition.ts:85:  ɵfac: () => T;
packages/compiler/src/injectable_compiler_2.ts:131:    // If types are the same, we can generate `factory: type.ɵfac`
packages/compiler/src/injectable_compiler_2.ts:133:    // the internal type has been resolved (`factory: function(t) { return type.ɵfac(t); }`)
packages/compiler/src/injectable_compiler_2.ts:135:        internalType.prop('ɵfac') :
packages/compiler/src/injectable_compiler_2.ts:137:                                                       'ɵfac', [o.variable('t')]))])
packages/compiler/src/render3/view/compiler.ts:286:  const ngFactoryDefStatement = new o.ClassStmt(
packages/compiler/src/render3/view/compiler.ts:288:      [new o.ClassField('ɵfac', o.INFERRED_TYPE, [o.StmtModifier.Static], factoryRes.factory)], [],
packages/compiler/src/render3/view/compiler.ts:296:  outputCtx.statements.push(ngFactoryDefStatement, directiveDefStatement);
packages/compiler/src/render3/view/compiler.ts:339:  const ngFactoryDefStatement = new o.ClassStmt(
packages/compiler/src/render3/view/compiler.ts:341:      [new o.ClassField('ɵfac', o.INFERRED_TYPE, [o.StmtModifier.Static], factoryRes.factory)], [],
packages/compiler/src/render3/view/compiler.ts:349:  outputCtx.statements.push(ngFactoryDefStatement, componentDefStatement);
packages/compiler/src/render3/r3_pipe_compiler.ts:106:  const ngFactoryDefStatement = new o.ClassStmt(
packages/compiler/src/render3/r3_pipe_compiler.ts:111:          /* name */ 'ɵfac',
packages/compiler/src/render3/r3_pipe_compiler.ts:130:  outputCtx.statements.push(ngFactoryDefStatement, pipeDefStatement);
packages/core/test/acceptance/di_spec.ts:1032:            `DEPRECATED: DI is instantiating a token "SubSubClass" that inherits its @Injectable decorator but does not provide one itself.\n` +
packages/core/test/acceptance/di_spec.ts:1063:            `DEPRECATED: DI is instantiating a token "MyRootService" that inherits its @Injectable decorator but does not provide one itself.\n` +
packages/core/test/render3/pipe_spec.ts:9:import {Injectable as _Injectable, Pipe as _Pipe, PipeTransform, WrappedValue, ɵɵdefineInjectable, ɵɵdefinePipe, ɵɵgetInheritedFactory, ɵɵinject} from '@angular/core';
packages/core/test/render3/pipe_spec.ts:75:  // differs from the JIT code in `TestBed`, because it includes a `ɵɵgetInheritedFactory` call
packages/core/test/render3/pipe_spec.ts:76:  // when the pipe is using inheritance.
packages/core/test/render3/pipe_spec.ts:100:      static ɵfac = (t?: any) => ɵɵgetInheritedFactory(t || SayHelloPipe)(SayHelloPipe);
packages/core/test/acceptance/inherit_definition_feature_spec.ts:18:describe('inheritance', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:20:      .it('should throw when trying to inherit a component from a directive', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:46:        }).toThrowError('Directives cannot inherit Components');
packages/core/test/acceptance/inherit_definition_feature_spec.ts:51:      // Assume this inheritance:
packages/core/test/acceptance/inherit_definition_feature_spec.ts:59:      //  1.  Sub1 as will walk the inheritance Sub1, Super, Base
packages/core/test/acceptance/inherit_definition_feature_spec.ts:60:      //  2.  Sub2 as will walk the inheritance Sub2, Super, Base
packages/core/test/acceptance/inherit_definition_feature_spec.ts:62:      // Notice that Super, Base will get walked twice. Because inheritance works by wrapping parent
packages/core/test/acceptance/inherit_definition_feature_spec.ts:130:    it('should be inherited when super is a directive', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:159:    it('should be inherited when super is a simple class', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:186:    it('should be inherited when super is a directive and grand-super is a directive', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:220:    it('should be inherited when super is a directive and grand-super is a simple class', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:252:    it('should be inherited when super is a simple class and grand-super is a directive', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:284:    it('should be inherited when super is a simple class and grand-super is a simple class', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:314:    it('should be inherited from undecorated super class which inherits from decorated one', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:674:      it('should inherit inputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:722:      it('should inherit outputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:837:      it('should inherit ContentChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:1234:      it('should inherit inputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:1283:      it('should inherit outputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:1404:    it('should inherit ContentChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:1804:      it('should inherit inputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:1858:      it('should inherit outputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:2004:    it('should inherit ContentChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:2414:      it('should inherit inputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:2460:      it('should inherit outputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:2575:    it('should inherit ContentChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:2640:  describe('of a directive inherited by a component', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:2972:      it('should inherit inputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3021:      it('should inherit outputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3145:    it('should inherit ContentChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3186:    it('should inherit ViewChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3259:  describe('of a directive inherited by a bare class and then by a component', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3592:      it('should inherit inputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3643:      it('should inherit outputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3781:    it('should inherit ContentChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3827:    it('should inherit ViewChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:3902:  describe('of a component inherited by a component', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4238:      it('should inherit inputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4288:      it('should inherit outputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4332:      onlyInIvy('View Engine does not inherit `host` metadata from superclass')
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4333:          .it('should work with inherited host bindings and animations', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4372:      onlyInIvy('View Engine does not inherit `host` metadata from superclass')
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4508:    it('should inherit ContentChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4553:    it('should inherit ViewChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4600:    it('should inherit host listeners from base class once', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4621:        // InheritDefinitionFeature logic (merging Child and Base host binding functions)
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4638:        // InheritDefinitionFeature logic (merging GrandChild and Child host binding functions)
packages/core/test/acceptance/inherit_definition_feature_spec.ts:4700:  describe('of a component inherited by a bare class then by a component', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:5038:      it('should inherit inputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:5090:      it('should inherit outputs', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:5146:      onlyInIvy('View Engine does not inherit `host` metadata from superclass')
packages/core/test/acceptance/inherit_definition_feature_spec.ts:5147:          .it('should compose animations across multiple inheritance levels', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:5306:    it('should inherit ContentChildren queries', () => {
packages/core/test/acceptance/inherit_definition_feature_spec.ts:5351:    it('should inherit ViewChildren queries', () => {

~~~

#### 3. bash

~~~
sed -n 625,672p packages/core/src/render3/di.ts; sed -n 735,765p packages/core/src/render3/definition.ts; sed -n 130,290p packages/core/src/di/interface/defs.ts; cat packages/compiler/src/render3/r3_factory.ts | sed -n 85,330p; grep -n "nheritedFactory" -r packages/compiler-cli/test packages/core/src packages/compiler-cli/src integration/_payload-limits.json goldens tools/public_api_guard | head -40; sed -n 60,135p packages/core/src/di/jit/util.ts
~~~

#### 4. bash

~~~
grep -n "describe(\|^import\|^} from\|  it('" packages/core/test/render3/di_spec.ts packages/core/test/render3/providers_spec.ts; sed -n 1005,1100p packages/core/test/acceptance/di_spec.ts; sed -n 60,130p packages/core/test/render3/pipe_spec.ts; git log --oneline -8 -S'getInheritedFactory' -- packages/core packages/compiler; ls; ls node_modules/.bin | grep -i "bazel\|jasmine\|ts-node\|tsc"; cat test.sh | head -60; ls dist; grep -n '"scripts"' -A45 package.json
~~~

**Result 3**

~~~
exit code 0, 1.4s
  constructor(
      private _tNode: TElementNode|TContainerNode|TElementContainerNode|null,
      private _lView: LView) {}

  get(token: any, notFoundValue?: any): any {
    return getOrCreateInjectable(this._tNode, this._lView, token, undefined, notFoundValue);
  }
}

/**
 * @codeGenApi
 */
export function ɵɵgetFactoryOf<T>(type: Type<any>): FactoryFn<T>|null {
  const typeAny = type as any;

  if (isForwardRef(type)) {
    return (() => {
             const factory = ɵɵgetFactoryOf<T>(resolveForwardRef(typeAny));
             return factory ? factory() : null;
           }) as any;
  }

  let factory = getFactoryDef<T>(typeAny);
  if (factory === null) {
    const injectorDef = getInjectorDef<T>(typeAny);
    factory = injectorDef && injectorDef.factory;
  }
  return factory || null;
}

/**
 * @codeGenApi
 */
export function ɵɵgetInheritedFactory<T>(type: Type<any>): (type: Type<T>) => T {
  return noSideEffects(() => {
    const proto = Object.getPrototypeOf(type.prototype).constructor as Type<any>;
    const factory = (proto as any)[NG_FACTORY_DEF] || ɵɵgetFactoryOf<T>(proto);
    if (factory !== null) {
      return factory;
    } else {
      // There is no factory defined. Either this was improper usage of inheritance
      // (no Angular decorator on the superclass) or there is no constructor at all
      // in the inheritance chain. Since the two cases cannot be distinguished, the
      // latter has to be assumed.
      return (t) => new t();
    }
  });
}
 * explicit. This would require some sort of migration strategy.
 */

export function getComponentDef<T>(type: any): ComponentDef<T>|null {
  return type[NG_COMP_DEF] || null;
}

export function getDirectiveDef<T>(type: any): DirectiveDef<T>|null {
  return type[NG_DIR_DEF] || null;
}

export function getPipeDef<T>(type: any): PipeDef<T>|null {
  return type[NG_PIPE_DEF] || null;
}

export function getFactoryDef<T>(type: any, throwNotFound: true): FactoryFn<T>;
export function getFactoryDef<T>(type: any): FactoryFn<T>|null;
export function getFactoryDef<T>(type: any, throwNotFound?: boolean): FactoryFn<T>|null {
  const hasFactoryDef = type.hasOwnProperty(NG_FACTORY_DEF);
  if (!hasFactoryDef && throwNotFound === true && ngDevMode) {
    throw new Error(`Type ${stringify(type)} does not have 'ɵfac' property.`);
  }
  return hasFactoryDef ? type[NG_FACTORY_DEF] : null;
}

export function getNgModuleDef<T>(type: any, throwNotFound: true): NgModuleDef<T>;
export function getNgModuleDef<T>(type: any): NgModuleDef<T>|null;
export function getNgModuleDef<T>(type: any, throwNotFound?: boolean): NgModuleDef<T>|null {
  const ngModuleDef = type[NG_MOD_DEF] || null;
  if (!ngModuleDef && throwNotFound === true) {
    throw new Error(`Type ${stringify(type)} does not have 'ɵmod' property.`);
 * `InjectableType`.
 *
 * Options:
 * * `providedIn` determines which injectors will include the injectable, by either associating it
 *   with an `@NgModule` or other `InjectorType`, or by specifying that this injectable should be
 *   provided in the `'root'` injector, which will be the application-level injector in most apps.
 * * `factory` gives the zero argument function which will create an instance of the injectable.
 *   The factory can call `inject` to access the `Injector` and request injection of dependencies.
 *
 * @codeGenApi
 */
export function ɵɵdefineInjectable<T>(opts: {
  token: unknown,
  providedIn?: Type<any>|'root'|'platform'|'any'|null, factory: () => T,
}): never {
  return ({
           token: opts.token,
           providedIn: opts.providedIn as any || null,
           factory: opts.factory,
           value: undefined,
         } as ɵɵInjectableDef<T>) as never;
}

/**
 * @deprecated in v8, delete after v10. This API should be used only be generated code, and that
 * code should now use ɵɵdefineInjectable instead.
 * @publicApi
 */
export const defineInjectable = ɵɵdefineInjectable;

/**
 * Construct an `InjectorDef` which configures an injector.
 *
 * This should be assigned to a static injector def (`ɵinj`) field on a type, which will then be an
 * `InjectorType`.
 *
 * Options:
 *
 * * `factory`: an `InjectorType` is an instantiable type, so a zero argument `factory` function to
 *   create the type must be provided. If that factory function needs to inject arguments, it can
 *   use the `inject` function.
 * * `providers`: an optional array of providers to add to the injector. Each provider must
 *   either have a factory or point to a type which has a `ɵprov` static property (the
 *   type must be an `InjectableType`).
 * * `imports`: an optional array of imports of other `InjectorType`s or `InjectorTypeWithModule`s
 *   whose providers will also be added to the injector. Locally provided types will override
 *   providers from imports.
 *
 * @publicApi
 */
export function ɵɵdefineInjector(options: {factory: () => any, providers?: any[], imports?: any[]}):
    never {
  return ({
           factory: options.factory,
           providers: options.providers || [],
           imports: options.imports || [],
         } as ɵɵInjectorDef<any>) as never;
}

/**
 * Read the injectable def (`ɵprov`) for `type` in a way which is immune to accidentally reading
 * inherited value.
 *
 * @param type A type which may have its own (non-inherited) `ɵprov`.
 */
export function getInjectableDef<T>(type: any): ɵɵInjectableDef<T>|null {
  return getOwnDefinition(type, type[NG_PROV_DEF]) ||
      getOwnDefinition(type, type[NG_INJECTABLE_DEF]);
}

/**
 * Return `def` only if it is defined directly on `type` and is not inherited from a base
 * class of `type`.
 *
 * The function `Object.hasOwnProperty` is not sufficient to distinguish this case because in older
 * browsers (e.g. IE10) static property inheritance is implemented by copying the properties.
 *
 * Instead, the definition's `token` is compared to the `type`, and if they don't match then the
 * property was not defined directly on the type itself, and was likely inherited. The
...[4368 characters omitted]...
nstead of the
 * standard one).
 */
export enum R3ResolvedDependencyType {
  /**
   * A normal token dependency.
   */
  Token = 0,

  /**
   * The dependency is for an attribute.
   *
   * The token expression is a string representing the attribute name.
   */
  Attribute = 1,

  /**
   * Injecting the `ChangeDetectorRef` token. Needs special handling when injected into a pipe.
   */
  ChangeDetectorRef = 2,

  /**
   * An invalid dependency (no token could be determined). An error should be thrown at runtime.
   */
  Invalid = 3,
}

/**
 * Metadata representing a single dependency to be injected into a constructor or function call.
 */
export interface R3DependencyMetadata {
  /**
   * An expression representing the token or value to be injected.
   */
  token: o.Expression;

  /**
   * If an @Attribute decorator is present, this is the literal type of the attribute name, or
   * the unknown type if no literal type is available (e.g. the attribute name is an expression).
   * Will be null otherwise.
   */
  attribute: o.Expression|null;

  /**
   * An enum indicating whether this dependency has special meaning to Angular and needs to be
   * injected specially.
   */
  resolved: R3ResolvedDependencyType;

  /**
   * Whether the dependency has an @Host qualifier.
   */
  host: boolean;

  /**
   * Whether the dependency has an @Optional qualifier.
   */
  optional: boolean;

  /**
   * Whether the dependency has an @Self qualifier.
   */
  self: boolean;

  /**
   * Whether the dependency has an @SkipSelf qualifier.
   */
  skipSelf: boolean;
}

export interface R3FactoryFn {
  factory: o.Expression;
  statements: o.Statement[];
  type: o.ExpressionType;
}

/**
 * Construct a factory function expression for the given `R3FactoryMetadata`.
 */
export function compileFactoryFunction(meta: R3FactoryMetadata): R3FactoryFn {
  const t = o.variable('t');
  const statements: o.Statement[] = [];
  let ctorDepsType: o.Type = o.NONE_TYPE;

  // The type to instantiate via constructor invocation. If there is no delegated factory, meaning
  // this type is always created by constructor invocation, then this is the type-to-create
  // parameter provided by the user (t) if specified, or the current type if not. If there is a
  // delegated factory (which is used to create the current type) then this is only the type-to-
  // create parameter (t).
  const typeForCtor = !isDelegatedMetadata(meta) ?
      new o.BinaryOperatorExpr(o.BinaryOperator.Or, t, meta.internalType) :
      t;

  let ctorExpr: o.Expression|null = null;
  if (meta.deps !== null) {
    // There is a constructor (either explicitly or implicitly defined).
    if (meta.deps !== 'invalid') {
      ctorExpr = new o.InstantiateExpr(
          typeForCtor,
          injectDependencies(meta.deps, meta.injectFn, meta.target === R3FactoryTarget.Pipe));

      ctorDepsType = createCtorDepsType(meta.deps);
    }
  } else {
    const baseFactory = o.variable(`ɵ${meta.name}_BaseFactory`);
    const getInheritedFactory = o.importExpr(R3.getInheritedFactory);
    const baseFactoryStmt =
        baseFactory.set(getInheritedFactory.callFn([meta.internalType]))
            .toDeclStmt(o.INFERRED_TYPE, [o.StmtModifier.Exported, o.StmtModifier.Final]);
    statements.push(baseFactoryStmt);

    // There is no constructor, use the base class' factory to construct typeForCtor.
    ctorExpr = baseFactory.callFn([typeForCtor]);
  }
  const ctorExprFinal = ctorExpr;

  const body: o.Statement[] = [];
  let retExpr: o.Expression|null = null;

  function makeConditionalFactory(nonCtorExpr: o.Expression): o.ReadVarExpr {
    const r = o.variable('r');
    body.push(r.set(o.NULL_EXPR).toDeclStmt());
    let ctorStmt: o.Statement|null = null;
    if (ctorExprFinal !== null) {
      ctorStmt = r.set(ctorExprFinal).toStmt();
    } else {
      ctorStmt = o.importExpr(R3.invalidFactory).callFn([]).toStmt();
    }
    body.push(o.ifStmt(t, [ctorStmt], [r.set(nonCtorExpr).toStmt()]));
    return r;
  }

  if (isDelegatedMetadata(meta) && meta.delegateType === R3FactoryDelegateType.Factory) {
    const delegateFactory = o.variable(`ɵ${meta.name}_BaseFactory`);
    const getFactoryOf = o.importExpr(R3.getFactoryOf);
    if (meta.delegate.isEquivalent(meta.internalType)) {
      throw new Error(`Illegal state: compiling factory that delegates to itself`);
    }
    const delegateFactoryStmt =
        delegateFactory.set(getFactoryOf.callFn([meta.delegate])).toDeclStmt(o.INFERRED_TYPE, [
          o.StmtModifier.Exported, o.StmtModifier.Final
        ]);

    statements.push(delegateFactoryStmt);
    retExpr = makeConditionalFactory(delegateFactory.callFn([]));
  } else if (isDelegatedMetadata(meta)) {
    // This type is created with a delegated factory. If a type parameter is not specified, call
    // the factory instead.
    const delegateArgs =
        injectDependencies(meta.delegateDeps, meta.injectFn, meta.target === R3FactoryTarget.Pipe);
    // Either call `new delegate(...)` or `delegate(...)` depending on meta.delegateType.
    const factoryExpr = new (
        meta.delegateType === R3FactoryDelegateType.Class ?
            o.InstantiateExpr :
            o.InvokeFunctionExpr)(meta.delegate, delegateArgs);
    retExpr = makeConditionalFactory(factoryExpr);
  } else if (isExpressionFactoryMetadata(meta)) {
    // TODO(alxhub): decide whether to lower the value here or in the caller
    retExpr = makeConditionalFactory(meta.expression);
  } else {
    retExpr = ctorExpr;
  }

  if (retExpr !== null) {
    body.push(new o.ReturnStatement(retExpr));
  } else {
    body.push(o.importExpr(R3.invalidFactory).callFn([]).toStmt());
  }

  return {
    factory: o.fn(
        [new o.FnParam('t', o.DYNAMIC_TYPE)], body, o.INFERRED_TYPE, undefined,
        `${meta.name}_Factory`),
    statements,
    type: o.expressionType(o.importExpr(
        R3.FactoryDef, [typeWithParameters(meta.type.type, meta.typeArgumentCount), ctorDepsType]))
  };
}

function injectDependencies(
    deps: R3DependencyMetadata[], injectFn: o.ExternalReference, isPipe: boolean): o.Expression[] {
  return deps.map((dep, index) => compileInjectDependency(dep, injectFn, isPipe, index));
}

function compileInjectDependency(
    dep: R3DependencyMetadata, injectFn: o.ExternalReference, isPipe: boolean,
    index: number): o.Expression {
  // Interpret the dependency according to its resolved type.
  switch (dep.resolved) {
    case R3ResolvedDependencyType.Token:
    case R3ResolvedDependencyType.ChangeDetectorRef:
      // Build up the injection flags according to the metadata.
      const flags = InjectFlags.Default | (dep.self ? InjectFlags.Self : 0) |
          (dep.skipSelf ? InjectFlags.SkipSelf : 0) | (dep.host ? InjectFlags.Host : 0) |
          (dep.optional ? InjectFlags.Optional : 0);

      // If this dependency is optional or otherwise has non-default flags, then additional
      // parameters describing how to inject the dependency must be passed to the inject function
      // that's being used.
      let flagsParam: o.LiteralExpr|null =
          (flags !== InjectFlags.Default || dep.optional) ? o.literal(flags) : null;

      // We have a separate instruction for injecting ChangeDetectorRef into a pipe.
      if (isPipe && dep.resolved === R3ResolvedDependencyType.ChangeDetectorRef) {
        return o.importExpr(R3.injectPipeChangeDetectorRef).callFn(flagsParam ? [flagsParam] : []);
      }

      // Build up the arguments to the injectFn call.
      const injectArgs = [dep.token];
      if (flagsParam) {
        injectArgs.push(flagsParam);
      }
      return o.importExpr(injectFn).callFn(injectArgs);
    case R3ResolvedDependencyType.Attribute:
      // In the case of attributes, the attribute name in question is given as the token.
      return o.importExpr(R3.injectAttribute).callFn([dep.token]);
    case R3ResolvedDependencyType.Invalid:
      return o.importExpr(R3.invalidFactoryDep).callFn([o.literal(index)]);
    default:
      return unsupported(
          `Unknown R3ResolvedDependencyType: ${R3ResolvedDependencyType[dep.resolved]}`);
  }
}
/bin/grep: integration/_payload-limits.json: No such file or directory
/bin/grep: tools/public_api_guard: No such file or directory
packages/compiler-cli/test/ngtsc/ngtsc_spec.ts:3664:      expect(jsContents).toContain('var \u0275Child_BaseFactory = i0.ɵɵgetInheritedFactory(Child)');
packages/compiler-cli/test/ngtsc/ngtsc_spec.ts:3691:      expect(jsContents).toContain('var \u0275Dir_BaseFactory = i0.ɵɵgetInheritedFactory(Dir)');
packages/core/src/core_render3_private_export.ts:147:  ɵɵgetInheritedFactory,
packages/core/src/render3/index.ts:18:export {ɵɵgetFactoryOf, ɵɵgetInheritedFactory} from './di';
packages/core/src/render3/jit/environment.ts:41:       'ɵɵgetInheritedFactory': r3.ɵɵgetInheritedFactory,
packages/core/src/render3/di.ts:658:export function ɵɵgetInheritedFactory<T>(type: Type<any>): (type: Type<T>) => T {
goldens/public-api/core/core.d.ts:833:export declare function ɵɵgetInheritedFactory<T>(type: Type<any>): (type: Type<T>) => T;
        meta.self = true;
      } else if (param instanceof Host || proto.ngMetadataName === 'Host') {
        meta.host = true;
      } else if (param instanceof Inject) {
        meta.token = param.token;
      } else if (param instanceof Attribute) {
        if (param.attributeName === undefined) {
          throw new Error(`Attribute name must be defined.`);
        }
        meta.token = param.attributeName;
        meta.resolved = compiler.R3ResolvedDependencyType.Attribute;
      } else if (param === ChangeDetectorRef) {
        meta.token = param;
        meta.resolved = compiler.R3ResolvedDependencyType.ChangeDetectorRef;
      } else {
        setTokenAndResolvedType(param);
      }
    }
  } else if (dep === undefined || (Array.isArray(dep) && dep.length === 0)) {
    meta.token = undefined;
    meta.resolved = R3ResolvedDependencyType.Invalid;
  } else {
    setTokenAndResolvedType(dep);
  }
  return meta;
}

~~~

**Result 4**

~~~
exit code 0, 7.4s
packages/core/test/render3/di_spec.ts:9:import {InjectFlags, Optional, Renderer2, Self} from '@angular/core';
packages/core/test/render3/di_spec.ts:10:import {createLView, createTView, getOrCreateTNode} from '@angular/core/src/render3/instructions/shared';
packages/core/test/render3/di_spec.ts:11:import {RenderFlags} from '@angular/core/src/render3/interfaces/definition';
packages/core/test/render3/di_spec.ts:13:import {ɵɵdefineComponent} from '../../src/render3/definition';
packages/core/test/render3/di_spec.ts:14:import {bloomAdd, bloomHashBitOrFactory as bloomHash, bloomHasToken, getOrCreateNodeInjectorForNode} from '../../src/render3/di';
packages/core/test/render3/di_spec.ts:15:import {ɵɵdefineDirective, ɵɵdirectiveInject, ɵɵelement, ɵɵelementEnd, ɵɵelementStart, ɵɵtext} from '../../src/render3/index';
packages/core/test/render3/di_spec.ts:16:import {TNODE} from '../../src/render3/interfaces/injector';
packages/core/test/render3/di_spec.ts:17:import {TNodeType} from '../../src/render3/interfaces/node';
packages/core/test/render3/di_spec.ts:18:import {isProceduralRenderer} from '../../src/render3/interfaces/renderer';
packages/core/test/render3/di_spec.ts:19:import {LViewFlags, TVIEW, TViewType} from '../../src/render3/interfaces/view';
packages/core/test/render3/di_spec.ts:20:import {enterView, leaveView} from '../../src/render3/state';
packages/core/test/render3/di_spec.ts:22:import {getRendererFactory2} from './imported_renderer2';
packages/core/test/render3/di_spec.ts:23:import {ComponentFixture, createComponent, createDirective} from './render_util';
packages/core/test/render3/di_spec.ts:25:describe('di', () => {
packages/core/test/render3/di_spec.ts:26:  describe('directive injection', () => {
packages/core/test/render3/di_spec.ts:35:    describe('flags', () => {
packages/core/test/render3/di_spec.ts:45:      describe('Optional', () => {
packages/core/test/render3/di_spec.ts:62:        it('should not throw if dependency is @Optional (limp mode)', () => {
packages/core/test/render3/di_spec.ts:77:      it('should check only the current node with @Self even with false positive', () => {
packages/core/test/render3/di_spec.ts:115:  describe('Renderer2', () => {
packages/core/test/render3/di_spec.ts:134:    it('should inject the Renderer2 used by the application', () => {
packages/core/test/render3/di_spec.ts:140:    it('should throw when injecting Renderer2 but the application is using Renderer3', () => {
packages/core/test/render3/di_spec.ts:145:  describe('ɵɵinject', () => {
packages/core/test/render3/di_spec.ts:146:    describe('bloom filter', () => {
packages/core/test/render3/di_spec.ts:184:      it('should add values', () => {
packages/core/test/render3/di_spec.ts:203:      it('should query values', () => {
packages/core/test/render3/di_spec.ts:226:  describe('getOrCreateNodeInjector', () => {
packages/core/test/render3/di_spec.ts:227:    it('should handle initial undefined state', () => {
packages/core/test/render3/providers_spec.ts:9:import {Component as _Component, ComponentFactoryResolver, ElementRef, Injectable as _Injectable, InjectFlags, InjectionToken, InjectorType, Provider, RendererFactory2, ViewContainerRef, ɵNgModuleDef as NgModuleDef, ɵɵdefineInjectable, ɵɵdefineInjector, ɵɵinject} from '../../src/core';
packages/core/test/render3/providers_spec.ts:10:import {forwardRef} from '../../src/di/forward_ref';
packages/core/test/render3/providers_spec.ts:11:import {createInjector} from '../../src/di/r3_injector';
packages/core/test/render3/providers_spec.ts:12:import {injectComponentFactoryResolver, ɵɵdefineComponent, ɵɵdefineDirective, ɵɵdirectiveInject, ɵɵelement, ɵɵelementEnd, ɵɵelementStart, ɵɵProvidersFeature, ɵɵtext, ɵɵtextInterpolate1} from '../../src/render3/index';
packages/core/test/render3/providers_spec.ts:13:import {RenderFlags} from '../../src/render3/interfaces/definition';
packages/core/test/render3/providers_spec.ts:14:import {NgModuleFactory} from '../../src/render3/ng_module_ref';
packages/core/test/render3/providers_spec.ts:15:import {getInjector} from '../../src/render3/util/discovery_utils';
packages/core/test/render3/providers_spec.ts:17:import {getRendererFactory2} from './imported_renderer2';
packages/core/test/render3/providers_spec.ts:18:import {ComponentFixture} from './render_util';
packages/core/test/render3/providers_spec.ts:30:describe('providers', () => {
packages/core/test/render3/providers_spec.ts:31:  describe('should support all types of Provider:', () => {
packages/core/test/render3/providers_spec.ts:72:    it('TypeProvider', () => {
packages/core/test/render3/providers_spec.ts:83:    it('ValueProvider', () => {
packages/core/test/render3/providers_spec.ts:94:    it('ClassProvider', () => {
packages/core/test/render3/providers_spec.ts:105:    it('ExistingProvider', () => {
packages/core/test/render3/providers_spec.ts:116:    it('FactoryProvider', () => {
packages/core/test/render3/providers_spec.ts:129:    it('ClassProvider with deps', () => {
packages/core/test/render3/providers_spec.ts:143:    it('ClassProvider with built-in deps', () => {
packages/core/test/render3/providers_spec.ts:157:    it('FactoryProvider with deps', () => {
packages/core/test/render3/providers_spec.ts:171:    it('FactoryProvider with built-in deps', () => {
packages/core/test/render3/providers_spec.ts:189:    it('ClassProvider with injectable', () => {
packages/core/test/render3/providers_spec.ts:200:    describe('forwardRef', () => {
packages/core/test/render3/providers_spec.ts:201:      it('forwardRef resolves later', (done) => {
packages/core/test/render3/providers_spec.ts:218:      it('ValueProvider wrapped in forwardRef', () => {
packages/core/test/render3/providers_spec.ts:234:      it('ClassProvider wrapped in forwardRef', () => {
packages/core/test/render3/providers_spec.ts:245:      it('ExistingProvider wrapped in forwardRef', () => {
packages/core/test/render3/providers_spec.ts:257:      it('@Inject annotation wrapped in forwardRef', () => {
packag
...[4568 characters omitted]...
with tokens from viewProviders',
packages/core/test/render3/providers_spec.ts:1147:    it('should make sure that parent service does not see overrides in child directives', () => {
packages/core/test/render3/providers_spec.ts:1170:  describe('injection flags', () => {
packages/core/test/render3/providers_spec.ts:1175:    it('should not fall through to ModuleInjector if flags limit the scope', () => {
packages/core/test/render3/providers_spec.ts:1189:  describe('from a node without injector', () => {
packages/core/test/render3/providers_spec.ts:1263:    it('should work from within the template', () => {
packages/core/test/render3/providers_spec.ts:1274:    it('should work from the host of the component', () => {
      class Dependency {
      }

      @Injectable()
      class SuperClass {
        constructor(public dep: Dependency) {}
      }

      // Note, no @Injectable decorators for these two classes
      class SubClass extends SuperClass {}
      class SubSubClass extends SubClass {}

      @Component({template: ''})
      class MyComp {
        constructor(public myService: SuperClass) {}
      }
      TestBed.configureTestingModule({
        declarations: [MyComp],
        providers: [{provide: SuperClass, useClass: SubSubClass}, Dependency]
      });

      const warnSpy = spyOn(console, 'warn');
      const fixture = TestBed.createComponent(MyComp);
      expect(fixture.componentInstance.myService.dep instanceof Dependency).toBe(true);

      if (ivyEnabled) {
        expect(warnSpy).toHaveBeenCalledWith(
            `DEPRECATED: DI is instantiating a token "SubSubClass" that inherits its @Injectable decorator but does not provide one itself.\n` +
            `This will become an error in v10. Please add @Injectable() to the "SubSubClass" class.`);
      }
    });

    it('should instantiate correct class when undecorated class extends an injectable', () => {
      @Injectable()
      class MyService {
        id = 1;
      }

      class MyRootService extends MyService {
        id = 2;
      }

      @Component({template: ''})
      class App {
      }

      TestBed.configureTestingModule({declarations: [App], providers: [MyRootService]});
      const warnSpy = spyOn(console, 'warn');
      const fixture = TestBed.createComponent(App);
      fixture.detectChanges();

      const provider = TestBed.inject(MyRootService);

      expect(provider instanceof MyRootService).toBe(true);
      expect(provider.id).toBe(2);

      if (ivyEnabled) {
        expect(warnSpy).toHaveBeenCalledWith(
            `DEPRECATED: DI is instantiating a token "MyRootService" that inherits its @Injectable decorator but does not provide one itself.\n` +
            `This will become an error in v10. Please add @Injectable() to the "MyRootService" class.`);
      }
    });

    it('should inject services in constructor with overloads', () => {
      @Injectable({providedIn: 'root'})
      class MyService {
      }

      @Injectable({providedIn: 'root'})
      class MyOtherService {
      }

      @Component({template: ''})
      class MyComp {
        constructor(myService: MyService);
        constructor(
            public myService: MyService, @Optional() public myOtherService?: MyOtherService) {}
      }
      TestBed.configureTestingModule({declarations: [MyComp]});
      const fixture = TestBed.createComponent(MyComp);
      fixture.detectChanges();

      expect(fixture.componentInstance.myService instanceof MyService).toBe(true);
      expect(fixture.componentInstance.myOtherService instanceof MyOtherService).toBe(true);
    });
  });

  describe('service injection with useClass', () => {
    @Injectable({providedIn: 'root'})
    class BarServiceDep {
      name = 'BarServiceDep';
    }

    @Injectable({providedIn: 'root'})
    class BarService {
      constructor(public dep: BarServiceDep) {}
    it('should force change detection', () => {
      const fixture =
          new TemplateFixture(createTemplate, updateTemplate, 2, 3, undefined, [WrappingPipe]);
      expect(fixture.html).toEqual('Bar');

      fixture.hostElement.childNodes[0]!.textContent = 'Foo';
      expect(fixture.html).toEqual('Foo');

      fixture.update();
      expect(fixture.html).toEqual('Bar');
    });
  });

  // This test isn't in `acceptance`, because we can't capture the same behavior that we want
  // when going through `TestBed`. Here we're testing the behavior of AOT-compiled code which
  // differs from the JIT code in `TestBed`, because it includes a `ɵɵgetInheritedFactory` call
  // when the pipe is using inheritance.
  it('should be able to use DI in a Pipe that extends an Injectable', () => {
    @Injectable({providedIn: 'root'})
    class SayHelloService {
      getHello() {
        return 'Hello there';
      }
      static ɵfac = () => new SayHelloService();
      static ɵprov = ɵɵdefineInjectable(
          {token: SayHelloService, factory: SayHelloService.ɵfac, providedIn: 'root'});
    }

    @Injectable()
    class ParentPipe {
      constructor(protected sayHelloService: SayHelloService) {}
      static ɵfac = (t?: any) => new(t || ParentPipe)(ɵɵinject(SayHelloService));
      static ɵprov = ɵɵdefineInjectable({token: ParentPipe, factory: ParentPipe.ɵfac});
    }

    @Pipe({name: 'sayHello', pure: true})
    class SayHelloPipe extends ParentPipe implements PipeTransform {
      transform() {
        return this.sayHelloService.getHello();
      }
      static ɵfac = (t?: any) => ɵɵgetInheritedFactory(t || SayHelloPipe)(SayHelloPipe);
      static ɵpipe = ɵɵdefinePipe({name: 'sayHello', type: SayHelloPipe, pure: true});
    }

    const fixture = new TemplateFixture(
        () => {
          ɵɵtext(0);
          ɵɵpipe(1, 'sayHello');
        },
        () => {
          ɵɵtextInterpolate1('', ɵɵpipeBind1(1, 1, null), '');
        },
        2, 3, undefined, [SayHelloPipe]);

    expect(fixture.html).toBe('Hello there');
  });
});
e17bde99f8 fix(ivy): error in AOT when pipe inherits constructor from injectable that uses DI (#35468)
138ca5a246 refactor(ivy): prefix all generated instructions (#29692)
c13f46c7c5 fix(ivy): enable packages/core/test/render3 test for AoT (#26863)
40bbfbf961 test(ivy): fix or disable failing ivy tests (#26735)
5be186035f feat(ivy): enable inheritance of factory functions in definitions (#25392)
BUILD.bazel
CHANGELOG.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
WORKSPACE
aio
browser-providers.conf.js
dev-infra
docs
goldens
gulpfile.js
integration
karma-js.conf.js
modules
node_modules
package.json
packages
protractor-perf.conf.js
scripts
shims_for_IE.js
test-events.js
test-main.js
third_party
tools
tslint.json
yarn.lock
yarn.lock.readme.md
bazel
bazelisk
ibazel
jasmine
ts-node
ts-node-script
ts-node-transpile-only
tsc
tsc_wrapped
/bin/cat: test.sh: No such file or directory
/bin/ls: cannot access 'dist': No such file or directory
18:  "scripts": {
19-    "/": "",
20-    "// 1": "Many developer of our checks/scripts/tools have moved to our ng-dev tool",
21-    "// 2": "Find the usage you are looking for with:",
22-    "// 3": "yarn ng-dev --help",
23-    "/ ": "",
24-    "preinstall": "node tools/yarn/check-yarn.js",
25-    "postinstall": "node scripts/webdriver-manager-update.js && node --preserve-symlinks --preserve-symlinks-main ./tools/postinstall-patches.js",
26-    "check-env": "gulp check-env",
27-    "test-ivy-aot": "bazelisk test --config=ivy --build_tag_filters=-no-ivy-aot,-fixme-ivy-aot --test_tag_filters=-no-ivy-aot,-fixme-ivy-aot",
28-    "test-non-ivy": "bazelisk test --build_tag_filters=-ivy-only --test_tag_filters=-ivy-only",
29-    "test-fixme-ivy-aot": "bazelisk test --config=ivy --build_tag_filters=-no-ivy-aot --test_tag_filters=-no-ivy-aot",
30-    "list-fixme-ivy-targets": "bazelisk query --output=label 'attr(\"tags\", \"\\[.*fixme-ivy.*\\]\", //...) except kind(\"sh_binary\", //...) except kind(\"devmode_js_sources\", //...)' | sort",
31-    "//circleci-win-comment": "See the test-win circleci job for why these are needed. If they are not needed anymore, remove them.",
32-    "circleci-win-ve": "bazelisk test --build_tag_filters=-ivy-only --test_tag_filters=-ivy-only,-browser:chromium-local //packages/compiler-cli/... //tools/ts-api-guardian/...",
33-    "circleci-win-ivy": "bazelisk test --config=ivy --build_tag_filters=-no-ivy-aot,-fixme-ivy-aot --test_tag_filters=-no-ivy-aot,-fixme-ivy-aot,-browser:chromium-local //packages/compiler-cli/... //tools/ts-api-guardian/...",
34-    "lint": "yarn -s tslint && yarn -s ng-dev format changed --check",
35-    "tslint": "tsc -p tools/tsconfig.json && tslint -c tslint.json \"+(packages|modules|scripts|tools)/**/*.+(js|ts)\"",
36-    "public-api:check": "node goldens/public-api/manage.js test",
37-    "public-api:update": "node goldens/public-api/manage.js accept",
38-    "ts-circular-deps": "ts-node --transpile-only -- dev-infra/ts-circular-dependencies/index.ts --config ./packages/circular-deps-test.conf.js",
39-    "ts-circular-deps:check": "yarn -s ts-circular-deps check",
40-    "ts-circular-deps:approve": "yarn -s ts-circular-deps approve",
41-    "ng-dev": "ts-node --transpile-only -- dev-infra/cli.ts"
42-  },
43-  "// 1": "dependencies are used locally and by bazel",
44-  "dependencies": {
45-    "@angular-devkit/architect": "0.900.3",
46-    "@angular-devkit/build-angular": "0.900.3",
47-    "@angular-devkit/build-optimizer": "0.900.3",
48-    "@angular-devkit/core": "9.0.3",
49-    "@angular-devkit/schematics": "9.0.3",
50-    "@babel/core": "^7.8.6",
51-    "@babel/generator": "^7.8.6",
52-    "@babel/template": "^7.8.6",
53-    "@babel/traverse": "^7.8.6",
54-    "@babel/types": "^7.8.6",
55-    "@bazel/jasmine": "1.6.0",
56-    "@bazel/karma": "1.6.0",
57-    "@bazel/protractor": "1.6.0",
58-    "@bazel/rollup": "1.6.0",
59-    "@bazel/terser": "1.6.0",
60-    "@bazel/typescript": "1.6.0",
61-    "@microsoft/api-extractor": "~7.6.0",
62-    "@octokit/rest": "16.28.7",
63-    "@schematics/angular": "9.0.3",

~~~

#### 5. bash

~~~
sed -n 185,290p packages/core/src/di/interface/defs.ts; sed -n 1,58p packages/core/src/di/jit/util.ts; grep -rn "compileFactoryFunction\|deps: null\|deps === null" packages/compiler/src packages/core/src packages/compiler-cli/src --include=*.ts | head -30; sed -n 60,140p packages/core/src/reflection/reflection_capabilities.ts
~~~

#### 6. bash

~~~
ls -a / /testbed ~ | head -80; ls tools packages; cat packages/tsconfig.json; which bazel node; node -v; ls ~/.cache 2>/dev/null; cat packages/core/test/BUILD.bazel | head -90; cat packages/core/src/ivy_switch.ts packages/core/src/ivy_switch/runtime/index.ts | tail -30
~~~

**Result 5**

~~~
exit code 0, 1.8s
           imports: options.imports || [],
         } as ɵɵInjectorDef<any>) as never;
}

/**
 * Read the injectable def (`ɵprov`) for `type` in a way which is immune to accidentally reading
 * inherited value.
 *
 * @param type A type which may have its own (non-inherited) `ɵprov`.
 */
export function getInjectableDef<T>(type: any): ɵɵInjectableDef<T>|null {
  return getOwnDefinition(type, type[NG_PROV_DEF]) ||
      getOwnDefinition(type, type[NG_INJECTABLE_DEF]);
}

/**
 * Return `def` only if it is defined directly on `type` and is not inherited from a base
 * class of `type`.
 *
 * The function `Object.hasOwnProperty` is not sufficient to distinguish this case because in older
 * browsers (e.g. IE10) static property inheritance is implemented by copying the properties.
 *
 * Instead, the definition's `token` is compared to the `type`, and if they don't match then the
 * property was not defined directly on the type itself, and was likely inherited. The definition
 * is only returned if the `type` matches the `def.token`.
 */
function getOwnDefinition<T>(type: any, def: ɵɵInjectableDef<T>): ɵɵInjectableDef<T>|null {
  return def && def.token === type ? def : null;
}

/**
 * Read the injectable def (`ɵprov`) for `type` or read the `ɵprov` from one of its ancestors.
 *
 * @param type A type which may have `ɵprov`, via inheritance.
 *
 * @deprecated Will be removed in v10, where an error will occur in the scenario if we find the
 * `ɵprov` on an ancestor only.
 */
export function getInheritedInjectableDef<T>(type: any): ɵɵInjectableDef<T>|null {
  // See `jit/injectable.ts#compileInjectable` for context on NG_PROV_DEF_FALLBACK.
  const def = type &&
      (type[NG_PROV_DEF] || type[NG_INJECTABLE_DEF] ||
       (type[NG_PROV_DEF_FALLBACK] && type[NG_PROV_DEF_FALLBACK]()));

  if (def) {
    const typeName = getTypeName(type);
    // TODO(FW-1307): Re-add ngDevMode when closure can handle it
    // ngDevMode &&
    console.warn(
        `DEPRECATED: DI is instantiating a token "${
            typeName}" that inherits its @Injectable decorator but does not provide one itself.\n` +
        `This will become an error in v10. Please add @Injectable() to the "${typeName}" class.`);
    return def;
  } else {
    return null;
  }
}

/** Gets the name of a type, accounting for some cross-browser differences. */
function getTypeName(type: any): string {
  // `Function.prototype.name` behaves differently between IE and other browsers. In most browsers
  // it'll always return the name of the function itself, no matter how many other functions it
  // inherits from. On IE the function doesn't have its own `name` property, but it takes it from
  // the lowest level in the prototype chain. E.g. if we have `class Foo extends Parent` most
  // browsers will evaluate `Foo.name` to `Foo` while IE will return `Parent`. We work around
  // the issue by converting the function to a string and parsing its name out that way via a regex.
  if (type.hasOwnProperty('name')) {
    return type.name;
  }

  const match = ('' + type).match(/^function\s*([^\s(]+)/);
  return match === null ? '' : match[1];
}

/**
 * Read the injector def type in a way which is immune to accidentally reading inherited value.
 *
 * @param type type which may have an injector def (`ɵinj`)
 */
export function getInjectorDef<T>(type: any): ɵɵInjectorDef<T>|null {
  return type && (type.hasOwnProperty(NG_INJ_DEF) || type.hasOwnProperty(NG_INJECTOR_DEF)) ?
      (type as any)[NG_INJ_DEF] :
      null;
}

export const NG_PROV_DEF = getClosureSafeProperty({ɵprov: getClosureSafeProperty});
export const NG_INJ_DEF = getClosureSafeProperty({ɵinj: getClosureSafeProperty});

// On IE10 properties defined via `defineProperty` won't be inherited by child classes,
// which will break inheriting the injectable definition from a grandparent through an
// undecorated parent class. We work around it by defining a fallback method which will be
// used to retrieve the definition. This should only be a problem in JIT mode, because in
// AOT TypeScript seems to have a workaround for static properties. When inheriting from an
// undecorated parent is no longer supported in v10, this can safely be removed.
export const NG_PROV_DEF_FALLBACK = getClosureSafeProperty({ɵprovFallback: getClosureSafeProperty});

// We need to keep these around so we can read off old defs if new defs are unavailable
export const NG_INJECTABLE_DEF = getClosureSafeProperty({ngInjectableDef: getClosureSafeProperty});
export const NG_INJECTOR_DEF = getClosureSafeProperty({ngInjectorDef: getClosureSafeProperty});
/**
 * @license
 * Copyright Google Inc. All Rights Reserved.
 *
 * Use of this source code is governed by an MIT-style license that can be
 * found in the LICENSE file at https://angular.io/license
 */

import {ChangeDetectorRef} from '../../change_detection/change_detector_ref';
import {CompilerFacade, getCompilerFacade, R3DependencyMetadataFacade, R3ResolvedDependencyType} from '../../compiler/compiler_facade';
import {Type} from '../../interface/type';
import {ReflectionCapabilities} from '../../reflection/reflection_capabilities';
import {Attribute, Host, Inject, Optional, Self, SkipSelf} from '../metadata';

let _reflect: ReflectionCapabilities|null = null;

export function getReflect(): ReflectionCapabilities {
  return (_reflect = _reflect || new ReflectionCapabilities());
}

export function reflectDependencies(type: Type<any>): R3DependencyMetadataFacade[] {
  return convertDependencies(getReflect().parameters(type));
}

export function convertDependencies(deps: any[]): R3DependencyMetadataFacade[] {
  const compiler = getCompilerFacade();
  return deps.map(dep => reflectDependency(compiler, dep));
}

function reflectDependency(compiler: CompilerFacade, dep: any|any[]): R3DependencyMetadataFacade {
  const meta: R3DependencyMetadataFacade = {
    token: null,
    host: false,
    optional: false,
    resolved: compiler.R3ResolvedDependencyType.Token,
    self: false,
    skipSelf: false,
  };

  function setTokenAndResolvedType(token: any): void {
    meta.resolved = compiler.R3ResolvedDependencyType.Token;
    meta.token = token;
  }

  if (Array.isArray(dep) && dep.length > 0) {
    for (let j = 0; j < dep.length; j++) {
      const param = dep[j];
      if (param === undefined) {
        // param may be undefined if type of dep is not set by ngtsc
        continue;
      }

      const proto = Object.getPrototypeOf(param);

      if (param instanceof Optional || proto.ngMetadataName === 'Optional') {
        meta.optional = true;
      } else if (param instanceof SkipSelf || proto.ngMetadataName === 'SkipSelf') {
        meta.skipSelf = true;
packages/compiler/src/injectable_compiler_2.ts:11:import {compileFactoryFunction, R3DependencyMetadata, R3FactoryDelegateType, R3FactoryMetadata, R3FactoryTarget} from './render3/r3_factory';
packages/compiler/src/injectable_compiler_2.ts:62:      result = compileFactoryFunction({
packages/compiler/src/injectable_compiler_2.ts:69:      result = compileFactoryFunction(factoryMeta);
packages/compiler/src/injectable_compiler_2.ts:76:      result = compileFactoryFunction({
packages/compiler/src/injectable_compiler_2.ts:92:    result = compileFactoryFunction({
packages/compiler/src/injectable_compiler_2.ts:98:    result = compileFactoryFunction({
packages/compiler/src/compiler.ts:99:export {R3DependencyMetadata, R3ResolvedDependencyType, compileFactoryFunction, R3FactoryMetadata, R3FactoryTarget} from './render3/r3_factory';
packages/compiler/src/render3/view/compiler.ts:25:import {compileFactoryFunction, R3DependencyMetadata, R3FactoryTarget, R3ResolvedDependencyType} from '../r3_factory';
packages/compiler/src/render3/view/compiler.ts:284:  const factoryRes = compileFactoryFunction(
packages/compiler/src/render3/view/compiler.ts:337:  const factoryRes = compileFactoryFunction(
packages/compiler/src/render3/r3_module_compiler.ts:15:import {compileFactoryFunction, R3DependencyMetadata, R3FactoryTarget} from './r3_factory';
packages/compiler/src/render3/r3_module_compiler.ts:237:  const result = compileFactoryFunction({
packages/compiler/src/render3/r3_pipe_compiler.ts:15:import {compileFactoryFunction, dependenciesFromGlobalMetadata, R3DependencyMetadata, R3FactoryTarget} from './r3_factory';
packages/compiler/src/render3/r3_pipe_compiler.ts:103:  const factoryRes = compileFactoryFunction(
packages/compiler/src/render3/r3_factory.ts:187:export function compileFactoryFunction(meta: R3FactoryMetadata): R3FactoryFn {
packages/compiler/src/jit_compiler_facade.ts:19:import {compileFactoryFunction, R3DependencyMetadata, R3FactoryTarget, R3ResolvedDependencyType} from './render3/r3_factory';
packages/compiler/src/jit_compiler_facade.ts:164:    const factoryRes = compileFactoryFunction({
packages/compiler-cli/src/ngtsc/annotations/src/util.ts:25:  deps: null;
packages/compiler-cli/src/ngtsc/annotations/src/util.ts:109:    return {deps: null, errors};
packages/compiler-cli/src/ngtsc/annotations/src/util.ts:165:  if (deps === null) {
packages/compiler-cli/src/ngtsc/annotations/src/util.ts:192:  if (deps === null) {
packages/compiler-cli/src/ngtsc/annotations/src/factory.ts:9:import {compileFactoryFunction, R3FactoryMetadata} from '@angular/compiler';
packages/compiler-cli/src/ngtsc/annotations/src/factory.ts:14:  const res = compileFactoryFunction(metadata);
    let result: any[][];

    if (typeof paramTypes === 'undefined') {
      result = newArray(paramAnnotations.length);
    } else {
      result = newArray(paramTypes.length);
    }

    for (let i = 0; i < result.length; i++) {
      // TS outputs Object for parameters without types, while Traceur omits
      // the annotations. For now we preserve the Traceur behavior to aid
      // migration, but this can be revisited.
      if (typeof paramTypes === 'undefined') {
        result[i] = [];
      } else if (paramTypes[i] && paramTypes[i] != Object) {
        result[i] = [paramTypes[i]];
      } else {
        result[i] = [];
      }
      if (paramAnnotations && paramAnnotations[i] != null) {
        result[i] = result[i].concat(paramAnnotations[i]);
      }
    }
    return result;
  }

  private _ownParameters(type: Type<any>, parentCtor: any): any[][]|null {
    const typeStr = type.toString();
    // If we have no decorators, we only have function.length as metadata.
    // In that case, to detect whether a child class declared an own constructor or not,
    // we need to look inside of that constructor to check whether it is
    // just calling the parent.
    // This also helps to work around for https://github.com/Microsoft/TypeScript/issues/12439
    // that sets 'design:paramtypes' to []
    // if a class inherits from another class but has no ctor declared itself.
    if (isDelegateCtor(typeStr)) {
      return null;
    }

    // Prefer the direct API.
    if ((<any>type).parameters && (<any>type).parameters !== parentCtor.parameters) {
      return (<any>type).parameters;
    }

    // API of tsickle for lowering decorators to properties on the class.
    const tsickleCtorParams = (<any>type).ctorParameters;
    if (tsickleCtorParams && tsickleCtorParams !== parentCtor.ctorParameters) {
      // Newer tsickle uses a function closure
      // Retain the non-function case for compatibility with older tsickle
      const ctorParameters =
          typeof tsickleCtorParams === 'function' ? tsickleCtorParams() : tsickleCtorParams;
      const paramTypes = ctorParameters.map((ctorParam: any) => ctorParam && ctorParam.type);
      const paramAnnotations = ctorParameters.map(
          (ctorParam: any) =>
              ctorParam && convertTsickleDecoratorIntoMetadata(ctorParam.decorators));
      return this._zipTypesAndAnnotations(paramTypes, paramAnnotations);
    }

    // API for metadata created by invoking the decorators.
    const paramAnnotations = type.hasOwnProperty(PARAMETERS) && (type as any)[PARAMETERS];
    const paramTypes = this._reflect && this._reflect.getOwnMetadata &&
        this._reflect.getOwnMetadata('design:paramtypes', type);
    if (paramTypes || paramAnnotations) {
      return this._zipTypesAndAnnotations(paramTypes, paramAnnotations);
    }

    // If a class has no decorators, at least create metadata
    // based on function.length.
    // Note: We know that this is a real constructor as we checked
    // the content of the constructor above.
    return newArray<any[]>(type.length);
  }

  parameters(type: Type<any>): any[][] {
    // Note: only report metadata if we have at least one class decorator
    // to stay in sync with the static reflector.
    if (!isType(type)) {
      return [];
    }
    const parentCtor = getParentCtor(type);
    let parameters = this._ownParameters(type, parentCtor);

~~~

**Result 6**

~~~
exit code 0, 1.8s
/:
.
..
.dockerenv
bin
boot
dev
etc
home
lib
lib64
media
mnt
opt
proc
root
run
sbin
srv
sys
testbed
tmp
usr
var

/root:
.
..
.bashrc
.cache
.config
.gitconfig
.gnupg
.npm
.profile

/testbed:
.
..
.bazelignore
.bazelrc
.bazelversion
.circleci
.clang-format
.devcontainer
.editorconfig
.git
.gitattributes
.github
.gitignore
.mailmap
.ng-dev-config.ts
.nvmrc
.pullapprove.yml
.vscode
.yarn
.yarnrc
BUILD.bazel
CHANGELOG.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
WORKSPACE
aio
browser-providers.conf.js
dev-infra
docs
goldens
gulpfile.js
integration
karma-js.conf.js
modules
node_modules
package.json
packages
protractor-perf.conf.js
scripts
shims_for_IE.js
test-events.js
packages:
BUILD.bazel
README.md
animations
bazel
benchpress
circular-deps-test.conf.js
common
compiler
compiler-cli
core
docs
elements
empty.ts
examples
forms
goog.d.ts
http
language-service
license-banner.txt
localize
platform-browser
platform-browser-dynamic
platform-server
platform-webworker
platform-webworker-dynamic
private
router
service-worker
system.d.ts
tsconfig-build-no-strict.json
tsconfig-build.json
tsconfig-test.json
tsconfig.json
types.d.ts
upgrade
zone.js

tools:
BUILD.bazel
brotli-cli
browsers
build
check-environment.js
circular_dependency_test
components
contributing-stats
defaults.bzl
gulp-tasks
inline-package-json-deps.js
jasmine-seed-generator.js
jsconfig.json
ng_benchmark.bzl
ng_rollup_bundle
ngcontainer
npm
npm_integration_test
postinstall-patches.js
rebase-pr.js
rxjs
saucelabs
size-tracking
source-map-test
symbol-extractor
testing
ts-api-guardian
tsconfig-test.json
tsconfig.json
tslint
types.d.ts
utils
utils.bzl
utils.inc
yarn
{
  "compilerOptions": {
    // Setting the "baseUrl" to a different directory than "packages/" because otherwise
    // packages like the native "http" module are resolved to the Angular "http" package.
    "baseUrl": "..",
    "declaration": true,
    "downlevelIteration": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "module": "commonjs",
    "strict": true,
    "moduleResolution": "node",
    "strictNullChecks": true,
    "strictPropertyInitialization": true,
    "outDir": "../dist/all/@angular",
    "noImplicitAny": true,
    "noFallthroughCasesInSwitch": true,
    "paths": {
      "selenium-webdriver": ["./node_modules/@types/selenium-webdriver/index.d.ts"],
      "rxjs/*": ["./node_modules/rxjs/*"],
      "@angular/*": ["./packages/*"],
      "zone.js/*": ["./packages/zone.js/*"],
      "e2e_util/*": ["./modules/e2e_util/*"]
    },
    "rootDir": ".",
    "inlineSourceMap": true,
    "lib": ["es5", "dom", "es2015.promise", "es2015.collection", "es2015.iterable", "es2015.core", "es2017.object"],
    "skipDefaultLibCheck": true,
    "skipLibCheck": true,
    "target": "es5",
    "types": ["angular"]
  },
  "bazelOptions": {
    "suppressTsconfigOverrideWarnings": true
  },
  "exclude": [
    "bazel",
    "common/locales",
    "compiler-cli/integrationtest",
    "core/schematics",
    "elements/schematics",
    // Do not build the example package because there are no legacy tests that need to be
    // built. Additionally the examples are not made compatible with the "strict" option.
    "examples/**",
    // Http doesn't need to built since it is no longer maintained and
    // will be removed eventually. See: FW-1392.
    "http/**",
    "language-service/test/project",
    "platform-server/integrationtest",
    // The webworker packages have deprecated and are not made compatible with the
    // strict flag. Until these packages are removed, we exclude them here.
    "platform-webworker/**",
    "platform-webworker-dynamic/**",
    "router/test/aot_ngsummary_test"
  ]
}
/usr/local/bin/bazel
/usr/local/bin/node
v10.24.1
pip
pypoetry
rosetta
uv
yarn
load("//tools:defaults.bzl", "jasmine_node_test", "karma_web_test_suite", "ts_library")
load("//tools/circular_dependency_test:index.bzl", "circular_dependency_test")

package(default_visibility = ["//visibility:public"])

circular_dependency_test(
    name = "circular_deps_test",
    entry_point = "angular/packages/core/index.js",
    deps = ["//packages/core"],
)

circular_dependency_test(
    name = "testing_circular_deps_test",
    entry_point = "angular/packages/core/testing/index.js",
    deps = ["//packages/core/testing"],
)

ts_library(
    name = "test_lib",
    testonly = True,
    srcs = glob(
        ["**/*.ts"],
        exclude = [
            "**/*_node_only_spec.ts",
        ],
    ),
    # Visible to //:saucelabs_unit_tests_poc target
    visibility = ["//:__pkg__"],
    deps = [
        "//packages/animations",
        "//packages/animations/browser",
        "//packages/animations/browser/testing",
        "//packages/common",
        "//packages/common/locales",
        "//packages/compiler",
        "//packages/compiler/testing",
        "//packages/core",
        "//packages/core/src/di/interface",
        "//packages/core/src/interface",
        "//packages/core/src/reflection",
        "//packages/core/src/util",
        "//packages/core/testing",
        "//packages/localize/init",
        "//packages/platform-browser",
        "//packages/platform-browser-dynamic",
        "//packages/platform-browser/animations",
        "//packages/platform-browser/testing",
        "//packages/private/testing",
        "//packages/router",
        "//packages/router/testing",
        "//packages/zone.js/lib:zone_d_ts",
        "@npm//rxjs",
    ],
)

ts_library(
    name = "test_node_only_lib",
    testonly = True,
    srcs = glob(["**/*_node_only_spec.ts"]),
    deps = [
        ":test_lib",
        "//packages/compiler",
        "//packages/compiler/testing",
        "//packages/core",
        "//packages/core/src/compiler",
        "//packages/core/testing",
        "//packages/platform-server",
        "//packages/platform-server/testing",
        "//packages/private/testing",
    ],
)

jasmine_node_test(
    name = "test",
    bootstrap = ["//tools/testing:node_es5"],
    shard_count = 4,
    deps = [
        ":test_lib",
        ":test_node_only_lib",
        "//packages/platform-server",
        "//packages/platform-server/testing",
        "//packages/zone.js/lib:zone_d_ts",
        "@npm//base64-js",
        "@npm//source-map",
    ],
)

karma_web_test_suite(
    name = "test_web",
    deps = [
/bin/cat: packages/core/src/ivy_switch/runtime/index.ts: No such file or directory
/**
 * @license
 * Copyright Google Inc. All Rights Reserved.
 *
 * Use of this source code is governed by an MIT-style license that can be
 * found in the LICENSE file at https://angular.io/license
 */

export const SWITCH_IVY_ENABLED__POST_R3__ = true;
const SWITCH_IVY_ENABLED__PRE_R3__ = false;
export const ivyEnabled = SWITCH_IVY_ENABLED__PRE_R3__;

~~~

#### 7. bash

~~~
ls tools/testing node_modules/@angular; cat tools/testing/init_node_no_angular_spec.ts tools/testing/init_node_spec.ts 2>/dev/null; sed -n 215,250p packages/core/test/render3/di_spec.ts; sed -n 3640,3695p packages/compiler-cli/test/ngtsc/ngtsc_spec.ts; grep -n "djacentStatements\|addDefinitions\|renderDefinitions" -r packages/compiler-cli/ngcc/src/rendering | head -20; ls node_modules | grep tsconfig-paths
~~~

**Result 7**

~~~
exit code 1, 0.6s
node_modules/@angular:
cli

tools/testing:
BUILD.bazel
README.md
fail.spec.js
init_browser_spec.ts
init_node_no_angular_spec.ts
init_node_spec.ts
/**
 * @license
 * Copyright Google Inc. All Rights Reserved.
 *
 * Use of this source code is governed by an MIT-style license that can be
 * found in the LICENSE file at https://angular.io/license
 */

(global as any).isNode = true;
(global as any).isBrowser = false;
/**
 * @license
 * Copyright Google Inc. All Rights Reserved.
 *
 * Use of this source code is governed by an MIT-style license that can be
 * found in the LICENSE file at https://angular.io/license
 */

import 'zone.js/lib/node/rollup-main';
import 'zone.js/lib/zone-spec/long-stack-trace';
import 'zone.js/lib/zone-spec/task-tracking';
import 'zone.js/lib/zone-spec/proxy';
import 'zone.js/lib/zone-spec/sync-test';
import 'zone.js/lib/zone-spec/async-test';
import 'zone.js/lib/zone-spec/fake-async-test';
import 'reflect-metadata/Reflect';

// Initialize jasmine with @bazel/jasmine boot() function. This will initialize
// global.jasmine so that it can be patched by zone.js jasmine-patch.js.
require('@bazel/jasmine').boot();
import 'zone.js/lib/jasmine/jasmine';

(global as any).isNode = true;
(global as any).isBrowser = false;

import '@angular/compiler'; // For JIT mode. Must be in front of any other @angular/* imports.
// Init TestBed
import {TestBed} from '@angular/core/testing';
import {ServerTestingModule, platformServerTesting} from '@angular/platform-server/testing/src/server';
import {DominoAdapter} from '@angular/platform-server/src/domino_adapter';
import {createDocument} from 'domino';

TestBed.initTestEnvironment(ServerTestingModule, platformServerTesting());
DominoAdapter.makeCurrent();
(global as any).document =
    (DominoAdapter as any).defaultDoc || ((DominoAdapter as any).defaultDoc = createDocument());
        expect(bloomHasToken(bloomHash(Dir33) as number, 0, mockTView.data)).toEqual(true);
        expect(bloomHasToken(bloomHash(Dir66) as number, 0, mockTView.data)).toEqual(true);
        expect(bloomHasToken(bloomHash(Dir99) as number, 0, mockTView.data)).toEqual(true);
        expect(bloomHasToken(bloomHash(Dir132) as number, 0, mockTView.data)).toEqual(true);
        expect(bloomHasToken(bloomHash(Dir165) as number, 0, mockTView.data)).toEqual(true);
        expect(bloomHasToken(bloomHash(Dir198) as number, 0, mockTView.data)).toEqual(true);
        expect(bloomHasToken(bloomHash(Dir231) as number, 0, mockTView.data)).toEqual(true);
      });
    });
  });

  describe('getOrCreateNodeInjector', () => {
    it('should handle initial undefined state', () => {
      const contentView = createLView(
          null, createTView(TViewType.Component, -1, null, 1, 0, null, null, null, null, null), {},
          LViewFlags.CheckAlways, null, null, {} as any, {} as any);
      enterView(contentView, null);
      try {
        const parentTNode =
            getOrCreateTNode(contentView[TVIEW], null, 0, TNodeType.Element, null, null);
        // Simulate the situation where the previous parent is not initialized.
        // This happens on first bootstrap because we don't init existing values
        // so that we have smaller HelloWorld.
        (parentTNode as {parent: any}).parent = undefined;

        const injector = getOrCreateNodeInjectorForNode(parentTNode, contentView);
        expect(injector).not.toEqual(-1);
      } finally {
        leaveView();
      }
    });
  });
});
        class Dep {}

        @Injectable()
        class Base {
          constructor(dep: Dep) {}
        }

        @Injectable()
        class Child extends Base {}

        @Injectable()
        class GrandChild extends Child {
          constructor() {
            super(null!);
          }
        }
    `);


      env.driveMain();
      const jsContents = env.getContents('test.js');

      expect(jsContents)
          .toContain('function Base_Factory(t) { return new (t || Base)(i0.ɵɵinject(Dep)); }');
      expect(jsContents).toContain('var \u0275Child_BaseFactory = i0.ɵɵgetInheritedFactory(Child)');
      expect(jsContents)
          .toContain('function Child_Factory(t) { return \u0275Child_BaseFactory(t || Child); }');
      expect(jsContents)
          .toContain('function GrandChild_Factory(t) { return new (t || GrandChild)(); }');
    });

    it('generates base factories for directives', () => {
      env.write(`test.ts`, `
        import {Directive} from '@angular/core';

        @Directive({
          selector: '[base]',
        })
        class Base {}

        @Directive({
          selector: '[test]',
        })
        class Dir extends Base {
        }
    `);


      env.driveMain();
      const jsContents = env.getContents('test.js');

      expect(jsContents).toContain('var \u0275Dir_BaseFactory = i0.ɵɵgetInheritedFactory(Dir)');
    });

    it('should wrap "directives" in component metadata in a closure when forward references are present',
       () => {
packages/compiler-cli/ngcc/src/rendering/dts_renderer.ts:55: * implement the `addImports`, `addDefinitions` and `removeDecorators` abstract methods.
packages/compiler-cli/ngcc/src/rendering/esm_rendering_formatter.ts:102:  addDefinitions(output: MagicString, compiledClass: CompiledClass, definitions: string): void {
packages/compiler-cli/ngcc/src/rendering/esm_rendering_formatter.ts:115:  addAdjacentStatements(output: MagicString, compiledClass: CompiledClass, statements: string):
packages/compiler-cli/ngcc/src/rendering/renderer.ts:30: * implement the `addImports`, `addDefinitions` and `removeDecorators` abstract methods.
packages/compiler-cli/ngcc/src/rendering/renderer.ts:86:            this.renderDefinitions(compiledFile.sourceFile, clazz, importManager);
packages/compiler-cli/ngcc/src/rendering/renderer.ts:87:        this.srcFormatter.addDefinitions(outputText, clazz, renderedDefinition);
packages/compiler-cli/ngcc/src/rendering/renderer.ts:90:            this.renderAdjacentStatements(compiledFile.sourceFile, clazz, importManager);
packages/compiler-cli/ngcc/src/rendering/renderer.ts:91:        this.srcFormatter.addAdjacentStatements(outputText, clazz, renderedStatements);
packages/compiler-cli/ngcc/src/rendering/renderer.ts:162:  private renderDefinitions(
packages/compiler-cli/ngcc/src/rendering/renderer.ts:179:  private renderAdjacentStatements(
packages/compiler-cli/ngcc/src/rendering/rendering_formatter.ts:40:  addDefinitions(output: MagicString, compiledClass: CompiledClass, definitions: string): void;
packages/compiler-cli/ngcc/src/rendering/rendering_formatter.ts:41:  addAdjacentStatements(output: MagicString, compiledClass: CompiledClass, statements: string):
packages/compiler-cli/ngcc/src/rendering/esm5_rendering_formatter.ts:25:  addDefinitions(output: MagicString, compiledClass: CompiledClass, definitions: string): void {

~~~

#### 8. edit

~~~
{
 "path": "packages/core/test/render3/di_spec.ts",
 "old": "        expect(injector).not.toEqual(-1);\n      } finally {\n        leaveView();\n      }\n    });\n  });\n",
 "new": "        expect(injector).not.toEqual(-1);\n      } finally {\n        leaveView();\n      }\n    });\n  });\n\n  // These tests aren't in `acceptance`, because the JIT compiler used by `TestBed` never generates\n  // `ɵɵgetInheritedFactory` calls. The static fields below mirror the output of the AOT compiler.\n  describe('ɵɵgetInheritedFactory', () => {\n    /** Custom decorator which replaces the class with a sub-class of it. */\n    function addFoo() {\n      return (constructor: Type<any>): any => class Extender extends constructor {\n        foo = 'bar';\n      };\n    }\n\n    /** Creates an instance the way DI would do it, based on the AOT output for a sub-class. */\n    function create(type: any): any {\n      return type.ɵfac();\n    }\n\n    it('should instantiate a service whose parent has a custom decorator', () => {\n      class TestServiceA {\n        static ɵfac = function TestServiceA_Factory(t?: any) {\n          return new (t || TestServiceA)();\n        };\n      }\n\n      @addFoo()\n      class TestServiceB extends TestServiceA {\n        static ɵfac = function TestServiceB_Factory(t?: any): any {\n          return ɵTestServiceB_BaseFactory(t || TestServiceB);\n        };\n      }\n      const ɵTestServiceB_BaseFactory = ɵɵgetInheritedFactory<any>(TestServiceB);\n\n      class TestService extends TestServiceB {\n        static ɵfac = function TestService_Factory(t?: any): any {\n          return ɵTestService_BaseFactory(t || TestService);\n        };\n      }\n      const ɵTestService_BaseFactory = ɵɵgetInheritedFactory<any>(TestService);\n\n      const service = create(TestService);\n      expect(service instanceof TestService).toBe(true);\n      expect(service.foo).toBe('bar');\n\n      const parent = create(TestServiceB);\n      expect(parent instanceof TestServiceB).toBe(true);\n      expect(parent instanceof TestService).toBe(false);\n      expect(parent.foo).toBe('bar');\n    });\n\n    it('should instantiate a class with a custom decorator if no ancestor has a factory', () => {\n      class Base {}\n\n      @addFoo()\n      class Service extends Base {\n        static ɵfac = function Service_Factory(t?: any): any {\n          return ɵService_BaseFactory(t || Service);\n        };\n      }\n      const ɵService_BaseFactory = ɵɵgetInheritedFactory<any>(Service);\n\n      expect(create(Service) instanceof Service).toBe(true);\n      expect(create(Service).foo).toBe('bar');\n    });\n\n    it('should find the correct factories without custom decorators', () => {\n      class GrandParent {\n        static ɵfac = function GrandParent_Factory() {};\n      }\n      class Parent extends GrandParent {\n        static ɵfac = function Parent_Factory() {};\n      }\n      class Child extends Parent {\n        static ɵfac = function Child_Factory() {};\n      }\n\n      expect(ɵɵgetInheritedFactory(Child).name).toBe('Parent_Factory');\n      expect(ɵɵgetInheritedFactory(Parent).name).toBe('GrandParent_Factory');\n      expect(ɵɵgetInheritedFactory(GrandParent).name).toBeFalsy();\n    });\n\n    it('should skip intermediate classes without a factory', () => {\n      class GrandParent {\n        static ɵfac = function GrandParent_Factory() {};\n      }\n      class Parent extends GrandParent {}\n      class Child extends Parent {\n        static ɵfac = function Child_Factory() {};\n      }\n\n      expect(ɵɵgetInheritedFactory(Child).name).toBe('GrandParent_Factory');\n    });\n\n    it('should find the correct factories if the grandparent has a custom decorator', () => {\n      @addFoo()\n      class GrandParent {\n        static ɵfac = function GrandParent_Factory() {};\n      }\n      class Parent extends GrandParent {\n        static ɵfac = function Parent_Factory() {};\n      }\n      class Child extends Parent {\n        static ɵfac = function Child_Factory() {};\n      }\n\n      expect(ɵɵgetInheritedFactory(Child).name).toBe('Parent_Factory');\n      expect(ɵɵgetInheritedFactory(Parent).name).toBe('GrandParent_Factory');\n      expect(ɵɵgetInheritedFactory(GrandParent).name).toBeFalsy();\n    });\n\n    it('should find the correct factories if the child has a custom decorator', () => {\n      class GrandParent {\n        static ɵfac = function GrandParent_Factory() {};\n      }\n      class Parent extends GrandParent {\n        static ɵfac = function Parent_Factory() {};\n      }\n      @addFoo()\n      class Child extends Parent {\n        static ɵfac = function Child_Factory() {};\n      }\n\n      expect(ɵɵgetInheritedFactory(Child).name).toBe('Parent_Factory');\n      expect(ɵɵgetInheritedFactory(Parent).name).toBe('GrandParent_Factory');\n      expect(ɵɵgetInheritedFactory(GrandParent).name).toBeFalsy();\n    });\n\n    it('should find the correct factories if all classes have several custom decorators', () => {\n      @addFoo()\n      @addFoo()\n      class GrandParent {\n        static ɵfac = function GrandParent_Factory() {};\n      }\n      @addFoo()\n      @addFoo()\n      class Parent extends GrandParent {\n        static ɵfac = function Parent_Factory() {};\n      }\n      @addFoo()\n      @addFoo()\n      class Child extends Parent {\n        static ɵfac = function Child_Factory() {};\n      }\n\n      expect(ɵɵgetInheritedFactory(Child).name).toBe('Parent_Factory');\n      expect(ɵɵgetInheritedFactory(Parent).name).toBe('GrandParent_Factory');\n      expect(ɵɵgetInheritedFactory(GrandParent).name).toBeFalsy();\n    });\n\n    it('should find the correct factories of modules with a custom decorator', () => {\n      class GrandParent {\n        static ɵinj = ɵɵdefineInjector({factory: function GrandParent_Factory() {}});\n      }\n      @addFoo()\n      class Parent extends GrandParent {\n        static ɵinj = ɵɵdefineInjector({factory: function Parent_Factory() {}});\n      }\n      class Child extends Parent {\n        static ɵinj = ɵɵdefineInjector({factory: function Child_Factory() {}});\n      }\n\n      expect(ɵɵgetInheritedFactory(Child).name).toBe('Parent_Factory');\n      expect(ɵɵgetInheritedFactory(Parent).name).toBe('GrandParent_Factory');\n      expect(ɵɵgetInheritedFactory(GrandParent).name).toBeFalsy();\n    });\n  });\n"
}
~~~

#### 9. edit

~~~
{
 "path": "packages/core/test/render3/di_spec.ts",
 "old": "import {InjectFlags, Optional, Renderer2, Self} from '@angular/core';",
 "new": "import {InjectFlags, Optional, Renderer2, Self, Type, ɵɵdefineInjector} from '@angular/core';"
}
~~~

#### 10. edit

~~~
{
 "path": "packages/core/test/render3/di_spec.ts",
 "old": "getOrCreateNodeInjectorForNode} from '../../src/render3/di';",
 "new": "getOrCreateNodeInjectorForNode, ɵɵgetInheritedFactory} from '../../src/render3/di';"
}
~~~

**Result 8**

~~~
Edited packages/core/test/render3/di_spec.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
Edited packages/core/test/render3/di_spec.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 10**

~~~
Edited packages/core/test/render3/di_spec.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "mkdir -p /tmp/r && cat > /tmp/r/run.sh <<'E'\n# compile the core tests to /tmp/out, then run the given specs\ncd /testbed\ncat > /tmp/r/tsconfig.json <<J\n{\"extends\":\"/testbed/packages/tsconfig.json\",\n \"compilerOptions\":{\"baseUrl\":\"/testbed\",\"rootDir\":\"/testbed\",\"outDir\":\"/tmp/out/node_modules/x\",\"declaration\":false,\"typeRoots\":[\"/testbed/node_modules/@types\"],\"types\":[\"angular\",\"jasmine\",\"node\",\"hammerjs\",\"systemjs\"]},\n \"files\":[\"/testbed/packages/types.d.ts\",\"/testbed/packages/goog.d.ts\",\"/testbed/packages/system.d.ts\",\"/testbed/tools/testing/init_node_spec.ts\",\n $(for f in \"$@\"; do printf '\"/testbed/%s\",' $f; done) \"/testbed/packages/core/index.ts\"], \"exclude\":[]}\nJ\nrm -rf /tmp/out; mkdir -p /tmp/out\ntime node --max-old-space-size=6000 node_modules/typescript/lib/tsc.js -p /tmp/r/tsconfig.json --outDir /tmp/out | head -30\nln -s /testbed/node_modules /tmp/out/node_modules\ncat > /tmp/r/go.js <<'J'\nconst M=require('module'),p=require('path'),fs=require('fs');const o=M._resolveFilename;\nM._resolveFilename=function(r,...a){let m;\n if((m=/^@angular\\/(.*)$/.exec(r))) r='/tmp/out/packages/'+m[1];\n else if((m=/^zone\\.js\\/(.*)$/.exec(r))) r='/tmp/out/packages/zone.js/'+m[1];\n return o.call(this,r,...a)};\nlet b=M.prototype.require;M.prototype.require=function(i){ if(i==='@bazel/jasmine')return {boot(){}};return b.apply(this,arguments)};\nrequire('/tmp/out/tools/testing/init_node_spec.js');\nprocess.argv.slice(2).filter(f=>f.endsWith('.ts')).forEach(f=>require('/tmp/out/'+f.replace(/ts$/,'js')));\nJ\ncat > /tmp/r/main.js <<'J'\nconst J=require('/testbed/node_modules/jasmine');const j=new J({projectBaseDir:'/tmp/out'});\nconst files=process.argv.slice(2);j.specFiles=['/tmp/r/go.js'];j.execute();\nJ\ncd /tmp/out && node main.js 2>/dev/null; NODE_PATH=/testbed/node_modules node /tmp/r/main.js \"$@\" 2>&1 | tail -${TAIL:-70}\nE\nbash /tmp/r/run.sh packages/core/test/render3/di_spec.ts packages/core/test/render3/pipe_spec.ts",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 93.2s

real	1m26.409s
user	1m38.107s
sys	0m4.809s
  Stack:
    Error: Expected 'GrandParent_Factory' to be falsy.
        at <Jasmine>
        at UserContext.<anonymous> (/tmp/out/packages/core/test/render3/di_spec.js:514:66)
        at ZoneDelegate.invoke (/tmp/out/packages/zone.js/lib/zone.js:390:26)
        at ProxyZoneSpec.onInvoke (/tmp/out/packages/zone.js/lib/zone-spec/proxy.js:116:39)

3) di ɵɵgetInheritedFactory should find the correct factories if the child has a custom decorator
  Message:
    Expected 'Child_Factory' to be 'Parent_Factory'.
  Stack:
    Error: Expected 'Child_Factory' to be 'Parent_Factory'.
        at <Jasmine>
        at UserContext.<anonymous> (/tmp/out/packages/core/test/render3/di_spec.js:473:60)
        at ZoneDelegate.invoke (/tmp/out/packages/zone.js/lib/zone.js:390:26)
        at ProxyZoneSpec.onInvoke (/tmp/out/packages/zone.js/lib/zone-spec/proxy.js:116:39)

4) di ɵɵgetInheritedFactory should instantiate a service whose parent has a custom decorator
  Message:
    RangeError: Maximum call stack size exceeded
  Stack:
        at <Jasmine>
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:313:66)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)
        at TestServiceB_Factory (/tmp/out/packages/core/test/render3/di_spec.js:314:28)

5) di ɵɵgetInheritedFactory should find the correct factories of modules with a custom decorator
  Message:
    Expected '' to be 'Parent_Factory'.
  Stack:
    Error: Expected '' to be 'Parent_Factory'.
        at <Jasmine>
        at UserContext.<anonymous> (/tmp/out/packages/core/test/render3/di_spec.js:542:60)
        at ZoneDelegate.invoke (/tmp/out/packages/zone.js/lib/zone.js:390:26)
        at ProxyZoneSpec.onInvoke (/tmp/out/packages/zone.js/lib/zone-spec/proxy.js:116:39)
  Message:
    Expected 'Parent_Factory' to be 'GrandParent_Factory'.
  Stack:
    Error: Expected 'Parent_Factory' to be 'GrandParent_Factory'.
        at <Jasmine>
        at UserContext.<anonymous> (/tmp/out/packages/core/test/render3/di_spec.js:543:61)
        at ZoneDelegate.invoke (/tmp/out/packages/zone.js/lib/zone.js:390:26)
        at ProxyZoneSpec.onInvoke (/tmp/out/packages/zone.js/lib/zone-spec/proxy.js:116:39)

6) di ɵɵgetInheritedFactory should instantiate a class with a custom decorator if no ancestor has a factory
  Message:
    RangeError: Maximum call stack size exceeded
  Stack:
        at <Jasmine>
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:354:56)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)
        at Service_Factory (/tmp/out/packages/core/test/render3/di_spec.js:355:28)

18 specs, 6 failures
Finished in 0.47 seconds
Randomized with seed 27079 (jasmine --random=true --seed=27079)

~~~

**Assistant**

~~~
The harness works and the tests reproduce the issue: "Maximum call stack size exceeded", repeating in `TestServiceB_Factory`. Next is the fix.
~~~

#### 12. edit

~~~
{
 "path": "packages/core/src/render3/di.ts",
 "old": "    const proto = Object.getPrototypeOf(type.prototype).constructor as Type<any>;\n    const factory = (proto as any)[NG_FACTORY_DEF] || ɵɵgetFactoryOf<T>(proto);\n    if (factory !== null) {\n      return factory;\n    } else {\n      // There is no factory defined. Either this was improper usage of inheritance\n      // (no Angular decorator on the superclass) or there is no constructor at all\n      // in the inheritance chain. Since the two cases cannot be distinguished, the\n      // latter has to be assumed.\n      return (t) => new t();\n    }\n  });",
 "new": "    // The first factory in the prototype chain, starting at the type itself, is the type's own one.\n    // It isn't necessarily defined on `type` directly: a custom class decorator can replace a class\n    // with a sub-class of it, in which case the class which holds the own factory is one or more\n    // levels up. Returning the own factory as the inherited one would make it call itself\n    // infinitely, so we look for the first factory that differs from it.\n    let ownFactory: FactoryFn<T>|null = null;\n    let proto = type.prototype;\n\n    while (proto && proto !== Object.prototype) {\n      const constructor = proto.constructor;\n      const factory: FactoryFn<T>|null =\n          constructor[NG_FACTORY_DEF] || ɵɵgetFactoryOf<T>(constructor);\n\n      if (ownFactory === null) {\n        ownFactory = factory;\n      } else if (factory !== null && factory !== ownFactory) {\n        return factory;\n      }\n\n      proto = Object.getPrototypeOf(proto);\n    }\n\n    // There is no factory defined. Either this was improper usage of inheritance\n    // (no Angular decorator on the superclass) or there is no constructor at all\n    // in the inheritance chain. Since the two cases cannot be distinguished, the\n    // latter has to be assumed.\n    return (t) => new t();\n  });"
}
~~~

**Result 12**

~~~
Edited packages/core/src/render3/di.ts (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; TAIL=40 bash /tmp/r/run.sh packages/core/test/render3/di_spec.ts packages/core/test/render3/pipe_spec.ts packages/core/test/render3/providers_spec.ts packages/core/test/acceptance/di_spec.ts packages/core/test/acceptance/inherit_definition_feature_spec.ts packages/core/test/acceptance/providers_spec.ts\nnode_modules/.bin/clang-format packages/core/src/render3/di.ts | diff packages/core/src/render3/di.ts - ; node_modules/.bin/clang-format packages/core/test/render3/di_spec.ts | diff packages/core/test/render3/di_spec.ts -; git status --short",
 "timeout_s": 600
}
~~~

**Result 13**

~~~
exit code 0, 78.4s

real	0m58.350s
user	1m7.845s
sys	0m3.740s
Running tests with document renderer...
Randomized with seed 32635
Started
.........................................................................................................................................................................................................................................................................


265 specs, 0 failures
Finished in 11.513 seconds
Randomized with seed 32635 (jasmine --random=true --seed=32635)
253,255c253
<       return (constructor: Type<any>): any => class Extender extends constructor {
<         foo = 'bar';
<       };
---
>       return (constructor: Type<any>): any => class Extender extends constructor { foo = 'bar'; };
 M packages/core/src/render3/di.ts
 M packages/core/test/render3/di_spec.ts

~~~

**Assistant**

~~~
The acceptance specs just ran in View Engine mode, so I'll flip the compiled output to Ivy and run them again. I'll also reformat the test helper.
~~~

#### 14. edit

~~~
{
 "path": "packages/core/test/render3/di_spec.ts",
 "old": "extends constructor {\n        foo = 'bar';\n      };\n    }",
 "new": "extends constructor { foo = 'bar'; };\n    }"
}
~~~

**Result 14**

~~~
Edited packages/core/test/render3/di_spec.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "cd /tmp/out; grep -rlE \"= \\w+__PRE_R3__;\" packages --include=*.js | xargs sed -i -E 's/= (\\w+)__PRE_R3__;/= \\1__POST_R3__;/'\nD=packages/core/test; NODE_PATH=/testbed/node_modules node /tmp/r/main.js $D/render3/di_spec.ts $D/render3/pipe_spec.ts $D/render3/providers_spec.ts $D/acceptance/di_spec.ts $D/acceptance/inherit_definition_feature_spec.ts $D/acceptance/providers_spec.ts 2>&1 | grep -v \"^.\\[32m\" | tail -40 | cut -c1-300\ncd /testbed; git diff packages/core/src; git status --short; rm -rf /tmp/out /tmp/r",
 "timeout_s": 300
}
~~~

**Result 15**

~~~
exit code 0, 4.5s
/tmp/out/packages/core/src/change_detection/change_detector_ref.js:71
var SWITCH_CHANGE_DETECTOR_REF_FACTORY = SWITCH_CHANGE_DETECTOR_REF_FACTORY__POST_R3__;
                                         ^

ReferenceError: SWITCH_CHANGE_DETECTOR_REF_FACTORY__POST_R3__ is not defined
    at Object.<anonymous> (/tmp/out/packages/core/src/change_detection/change_detector_ref.js:71:42)
    at Module._compile (internal/modules/cjs/loader.js:778:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:789:10)
    at Module.load (internal/modules/cjs/loader.js:653:32)
    at tryModuleLoad (internal/modules/cjs/loader.js:593:12)
    at Function.Module._load (internal/modules/cjs/loader.js:585:3)
    at Module.require (internal/modules/cjs/loader.js:692:17)
    at Module.M.require (/tmp/r/go.js:6:111)
    at require (internal/modules/cjs/helpers.js:25:18)
    at Object.<anonymous> (/tmp/out/packages/core/src/di/jit/util.js:10:29)
diff --git a/packages/core/src/render3/di.ts b/packages/core/src/render3/di.ts
index 14a40667cd..878df49c70 100644
--- a/packages/core/src/render3/di.ts
+++ b/packages/core/src/render3/di.ts
@@ -657,16 +657,32 @@ export function ɵɵgetFactoryOf<T>(type: Type<any>): FactoryFn<T>|null {
  */
 export function ɵɵgetInheritedFactory<T>(type: Type<any>): (type: Type<T>) => T {
   return noSideEffects(() => {
-    const proto = Object.getPrototypeOf(type.prototype).constructor as Type<any>;
-    const factory = (proto as any)[NG_FACTORY_DEF] || ɵɵgetFactoryOf<T>(proto);
-    if (factory !== null) {
-      return factory;
-    } else {
-      // There is no factory defined. Either this was improper usage of inheritance
-      // (no Angular decorator on the superclass) or there is no constructor at all
-      // in the inheritance chain. Since the two cases cannot be distinguished, the
-      // latter has to be assumed.
-      return (t) => new t();
+    // The first factory in the prototype chain, starting at the type itself, is the type's own one.
+    // It isn't necessarily defined on `type` directly: a custom class decorator can replace a class
+    // with a sub-class of it, in which case the class which holds the own factory is one or more
+    // levels up. Returning the own factory as the inherited one would make it call itself
+    // infinitely, so we look for the first factory that differs from it.
+    let ownFactory: FactoryFn<T>|null = null;
+    let proto = type.prototype;
+
+    while (proto && proto !== Object.prototype) {
+      const constructor = proto.constructor;
+      const factory: FactoryFn<T>|null =
+          constructor[NG_FACTORY_DEF] || ɵɵgetFactoryOf<T>(constructor);
+
+      if (ownFactory === null) {
+        ownFactory = factory;
+      } else if (factory !== null && factory !== ownFactory) {
+        return factory;
+      }
+
+      proto = Object.getPrototypeOf(proto);
     }
+
+    // There is no factory defined. Either this was improper usage of inheritance
+    // (no Angular decorator on the superclass) or there is no constructor at all
+    // in the inheritance chain. Since the two cases cannot be distinguished, the
+    // latter has to be assumed.
+    return (t) => new t();
   });
 }
 M packages/core/src/render3/di.ts
 M packages/core/test/render3/di_spec.ts

~~~

**Assistant**

~~~
I fixed the infinite recursion with a change to `ɵɵgetInheritedFactory` in `packages/core/src/render3/di.ts`. The new tests and the related existing specs I ran pass (265 specs, View Engine mode).

**Cause:** a custom class decorator like the issue's `@testDecorator()` can replace a class with a subclass of itself. `ɵɵgetInheritedFactory(TestServiceB)` looked only one level up, so it landed on the original `TestServiceB`. It then returned that class's own factory as the "inherited" one, and the factory called itself forever.

**Fix:** the function now walks up the prototype chain. The first factory it finds counts as the type's own, and it returns the first one that differs. If there isn't one, it falls back to `new t()` as before. This is one general rule, so it covers:
- **Kinds of class:** services, directives, components and pipes, plus NgModules, whose factory is stored in `ɵinj`.
- **Decorator placement:** several stacked custom decorators, or a decorated child, parent or grandparent.

The function's signature is unchanged, so no public types or API goldens needed updating.

**Behaviour change:** if there's an undecorated class between two NgModules, the child now finds the grandparent's factory. Before, it fell back to `new t()`. Services, directives and pipes already worked this way.

**Tests:** I added a `ɵɵgetInheritedFactory` block to `packages/core/test/render3/di_spec.ts`. It includes the issue's class hierarchy written the way the AOT compiler outputs it, because JIT compilation never calls this function. Six of the new cases failed before the fix, two of them with the reported "Maximum call stack size exceeded".

**Not run:**
- **Ivy mode:** I compiled and ran the specs directly rather than through Bazel. My attempt to re-run them in Ivy mode failed on a setup error in my script.
- **Real AOT build:** I didn't build the issue's reproduction app.

Your CI's Ivy test run is worth checking for both.
~~~

Session completed.
