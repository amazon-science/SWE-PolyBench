# microsoft__vscode-113837

Local evaluation result: unresolved.

Submitted patch SHA-256: `37f19ed8f3f8b953b5fefb545a41d53df3dfbd584d54a0560d0de3259ea985ce`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -n "" src/vs/base/common/filters.ts | sed -n 370,900p
~~~

#### 2. bash

~~~
cd /testbed; grep -n "" src/vs/base/test/common/filters.test.ts | sed -n 190,620p; grep -rln "fuzzyScore\|anyScore\|createMatches" src --include=*.ts; grep -n '"test\|mocha' package.json; ls test/unit out 2>/dev/null | head -40
~~~

**Result 1**

~~~
exit code 0, 0.7s
bd5c20448c Merge pull request #114129 from microsoft/alex/configuration-editing-tests-improvements
c173fb7d72 #114144 revert showing cached theme icons
088304c996 #114144 - Do not cache only uri icon
 M package.json
 M yarn.lock
370:	if (result) {
371:		return result;
372:	}
373:	let matches = 0;
374:	let score = 0;
375:	let idx = _wordPos;
376:	for (let patternPos = 0; patternPos < lowPattern.length && patternPos < _maxLen; ++patternPos) {
377:		const wordPos = lowWord.indexOf(lowPattern.charAt(patternPos), idx);
378:		if (wordPos >= 0) {
379:			score += 1;
380:			matches += 2 ** wordPos;
381:			idx = wordPos + 1;
382:
383:		} else if (matches !== 0) {
384:			// once we have started matching things
385:			// we need to match the remaining pattern
386:			// characters
387:			break;
388:		}
389:	}
390:	return [score, matches, _wordPos];
391:}
392:
393://#region --- fuzzyScore ---
394:
395:export function createMatches(score: undefined | FuzzyScore): IMatch[] {
396:	if (typeof score === 'undefined') {
397:		return [];
398:	}
399:
400:	const matches = score[1].toString(2);
401:	const wordStart = score[2];
402:	const res: IMatch[] = [];
403:
404:	for (let pos = wordStart; pos < _maxLen; pos++) {
405:		if (matches[matches.length - (pos + 1)] === '1') {
406:			const last = res[res.length - 1];
407:			if (last && last.end === pos) {
408:				last.end = pos + 1;
409:			} else {
410:				res.push({ start: pos, end: pos + 1 });
411:			}
412:		}
413:	}
414:	return res;
415:}
416:
417:const _maxLen = 128;
418:
419:function initTable() {
420:	const table: number[][] = [];
421:	const row: number[] = [0];
422:	for (let i = 1; i <= _maxLen; i++) {
423:		row.push(-i);
424:	}
425:	for (let i = 0; i <= _maxLen; i++) {
426:		const thisRow = row.slice(0);
427:		thisRow[0] = -i;
428:		table.push(thisRow);
429:	}
430:	return table;
431:}
432:
433:const _table = initTable();
434:const _scores = initTable();
435:const _arrows = <Arrow[][]>initTable();
436:const _debug = false;
437:
438:function printTable(table: number[][], pattern: string, patternLen: number, word: string, wordLen: number): string {
439:	function pad(s: string, n: number, pad = ' ') {
440:		while (s.length < n) {
441:			s = pad + s;
442:		}
443:		return s;
444:	}
445:	let ret = ` |   |${word.split('').map(c => pad(c, 3)).join('|')}\n`;
446:
447:	for (let i = 0; i <= patternLen; i++) {
448:		if (i === 0) {
449:			ret += ' |';
450:		} else {
451:			ret += `${pattern[i - 1]}|`;
452:		}
453:		ret += table[i].slice(0, wordLen + 1).map(n => pad(n.toString(), 3)).join('|') + '\n';
454:	}
455:	return ret;
456:}
457:
458:function printTables(pattern: string, patternStart: number, word: string, wordStart: number): void {
459:	pattern = pattern.substr(patternStart);
460:	word = word.substr(wordStart);
461:	console.log(printTable(_table, pattern, pattern.length, word, word.length));
462:	console.log(printTable(_arrows, pattern, pattern.length, word, word.length));
463:	console.log(printTable(_scores, pattern, pattern.length, word, word.length));
464:}
465:
466:function isSeparatorAtPos(value: string, index: number): boolean {
467:	if (index < 0 || index >= value.length) {
468:		return false;
469:	}
470:	const code = value.charCodeAt(index);
471:	switch (code) {
472:		case CharCode.Underline:
473:		case CharCode.Dash:
474:		case CharCode.Period:
475:		case CharCode.Space:
476:		case CharCode.Slash:
477:		case CharCode.Backslash:
478:		case CharCode.SingleQuote:
479:		case CharCode.DoubleQuote:
480:		case CharCode.Colon:
481:		case CharCode.DollarSign:
482:			return true;
483:		default:
484:			return false;
485:	}
486:}
487:
488:function isWhitespaceAtPos(value: string, index: number): boolean {
489:	if (index < 0 || index >= value.length) {
490:		return false;
491:	}
492:	const code = value.charCodeAt(index);
493:	switch (code) {
494:		case CharCode.Space:
495:		case CharCode.Tab:
496:			return true;
497:		default:
498:			return false;
499:	}
500:}
501:
502:function isUpperCaseAtPos(pos: number, word: string, wordLow: string): boolean {
503:	return word[pos] !== wordLow[pos];
504:}
505:
506:export function isPatternInWord(patternLow: string, patternPos: number, patternLen: number, wordLow: string, wordPos: number, wordLen: number): boolean {
507:	while (patternPos < patternLen && wordPos < wordLen) {
508:		if (patternLow[patternPos] === wordLow[wordPos]) {
509:			patternPos += 1;
510:		}
511:		wordPos += 1;
512:	}
513:	return patternPos === patternLen; // pattern must be exhausted
514:}
515:
516:const enum Arrow { Top = 0b1, Diag = 0b10, Left = 0b100 }
517:
518:/**
519: * A tuple of three values.
520: * 0. the score
521: * 1. the matches encoded as bitmask (2^53)
522: * 2. the offset at which matching started
523: */
524:export type FuzzyScore = [number, number, number];
525:
526:export namespace FuzzyScore {
527:	/**
528:	 * No matches and value `-100`
529:	 */
530:	export const Default: [-100, 0, 0] = <[-100, 0, 0]>Object.freeze([-100, 0, 0]);
531:
532:	export function isDefault(score?: FuzzyScore): score is [-100, 0, 0] {
533:		return !score || (score[0] === -100 && score[1] === 0 && score[2] === 0);
534:	}
535:}
536:
537:export interface FuzzyScorer {
538:	(pattern: string, lowPattern: string, patternPos: number, word: string, lowWord: string, wordPos: number, firstMatchCanBeWeak: boolean): FuzzyScore | undefined;
539:}
540:
541:export function fuzzyScore(pattern: string, patternLow: string, patternStart: number, word: string, wordLow: string, wordStart: number, firstMatchCanBeWeak: boolean): FuzzyScore | undefined {
542:
543:	const patternLen = pattern.length > _maxLen ? _maxLen : pattern.length;
544:	const wordLen = word.length > _maxLen ? _maxLen : word.length;
545:
546:	if (patternStart >= patternLen || wordStart >= wordLen || (patternLen - patternStart) > (wordLen - wordStart)) {
547:		return undefined;
548:	}
549:
550:	// Run a simple check if the characters of pattern occur
551:	// (in order) at all in word. If that isn't the case we
552:	// stop because no match will be possible
553:	if (!isPatternInWord(patternLow, patternStart, patternLen, wordLow, wordStart, wordLen)) {
554:		return undefined;
555:	}
556:
557:	let row: number = 1;
558:	let column: number = 1;
559:	let patternPos = patternStart;
560:	let wordPos = wordStart;
561:
562:	let hasStrongFirstMatch = false;
563:
564:	// There will be a match, fill in tables
565:	for (row = 1, patternPos = patternStart; patternPos < patternLen; row++, patternPos++) {
566:
567:		for (column = 1, wordPos = wordStart; wordPos < wordLen; column++, wordPos++) {
568:
569:			const score = _doScore(pattern, patternLow, patternPos, patternStart, word, wordLow, wordPos);
570:
571:			if (patternPos === patternStart && score > 1) {
572:				hasStrongFirstMatch = true;
573:			}
574:
575:			_scores[row][column] = score;
576:
577:			const diag = _table[row - 1][column - 1] + (score > 1 ? 1 : score);
578:			const top = _table[row - 1][column] + -1;
579:			const left = _table[row][column - 1] + -1;
580:
581:			if (left >= top) {
582:				// left or diag
583:				if (left > diag) {
584:					_table[row][column] = left;
585:					_arrows[row][column] = Arrow.Left;
586:				} else if (left === diag) {
587:					_table[row][column] = left;
588:					_arrows[row][column] = Arrow.Left | Arrow.Diag;
589:				} else {
590:					_table[row][column] = diag;
591:					_arrows[row][column] = Arrow.Diag;
592:				}
593:			} else {
594:				// top or diag
595:				if (top > diag) {
596:					_table[row][column] = top;
597:					_arrows[row][column] = Arrow.Top;
598:				} else if (top === diag) {
599:					_table[row][column] = top;
600:					_arrows[row][column] = Arrow.Top | Arrow.Diag;
601:				} else {
602:					_table[row][column] = diag;
603:					_arrows[row][column] = Arrow.Diag;
604:				}
605:			}
606:		}
607:	}
608:
609:	if (_debug) {
610:		printTables(pattern, patternStart, word, wordStart);
611:	}
612:
613:	if (!hasStrongFirstMatch && !firstMatchCanBeWeak) {
614:		return undefined;
615:	}
616:
617:	_matchesCount = 0;
618:	_topScore = -100;
619:	_wordStart = wordStart;
620:	_firstMatchCanBeWeak = firstMatchCanBeWeak;
621:
622:	_findAllMatches2(row - 1, column - 1, patternLen === wordLen ? 1 : 0, 0, false);
623:	if (_matchesCount === 0) {
624:		return undefined;
625:	}
626:
627:	return [_topScore, _topMatch2, wordStart];
628:}
629:
630:function _doScore(pattern: string, patternLow: string, patternPos: number, patternStart: number, word: string, wordLow: string, wordPos: number) {
631:	if (patternLow[patternPos] !== wordLow[wordPos]) {
632:		return -1;
633:	}
634:	if (wordPos === (patternPos - patternStart)) {
635:		// common prefix: `foobar <-> foobaz`
636:		//                            ^^^^^
637:		if (pattern[patternPos] === word[wordPos]) {
638:			return 7;
639:		} else {
640:			return 5;
641:		}
642:	} else if (isUpperCaseAtPos(wordPos, word, wordLow) && (wordPos === 0 || !isUpperCaseAtPos(wordPos - 1, word, wordLow))) {
643:		// hitting upper-case: `foo <-> forOthers`
644:		//                              ^^ ^
645:		if (pattern[patternPos] === word[wordPos]) {
646:			return 7;
647:		} else {
648:			return 5;
649:		}
650:	} else if (isSeparatorAtPos(wordLow, wordPos) && (wordPos === 0 || !isSeparatorAtPos(wordLow, wordPos - 1))) {
651:		// hitting a separator: `. <-> foo.bar`
652:		//                                ^
653:		return 5;
654:
655:	} else if (isSeparatorAtPos(wordLow, wordPos - 1) || isWhitespaceAtPos(wordLow, wordPos - 1)) {
656:		// post separator: `foo <-> bar_foo`
657:		//                              ^^^
658:		return 5;
659:
660:	} else {
661:		return 1;
662:	}
663:}
664:
665:let _matchesCount: number = 0;
666:let _topMatch2: number = 0;
667:let _topScore: number = 0;
668:let _wordStart: number = 0;
669:let _firstMatchCanBeWeak: boolean = false;
670:
671:function _findAllMatches2(row: number, column: number, total: number, matches: number, lastMatched: boolean): void {
672:
673:	if (_matchesCount >= 10 || total < -25) {
674:		// stop when having already 10 results, or
675:		// when a potential alignment as already 5 gaps
676:		return;
677:	}
678:
679:	let simpleMatchCount = 0;
680:
681:	while (row > 0 && column > 0) {
682:
683:		const score = _scores[row][column];
684:		const arrow = _arrows[row][column];
685:
686:		if (arrow === Arrow.Left) {
687:			// left -> no match, skip a word character
688:			column -= 1;
689:			if (lastMatched) {
690:				total -= 5; // new gap penalty
691:			} else if (matches !== 0) {
692:				total -= 1; // gap penalty after first match
693:			}
694:			lastMatched = false;
695:			simpleMatchCount = 0;
696:
697:		} else if (arrow & Arrow.Diag) {
698:
699:			if (arrow & Arrow.Left) {
700:				// left
701:				_findAllMatches2(
702:					row,
703:					column - 1,
704:					matches !== 0 ? total - 1 : total, // gap penalty after first match
705:					matches,
706:					lastMatched
707:				);
708:			}
709:
710:			// diag
711:			total += score;
712:			row -= 1;
713:			column -= 1;
714:			lastMatched = true;
715:
716:			// match -> set a 1 at the word pos
717:			matches += 2 ** (column + _wordStart);
718:
719:			// count simple matches and boost a row of
720:			// simple matches when they yield in a
721:			// strong match.
722:			if (score === 1) {
723:				simpleMatchCount += 1;
724:
725:				if (row === 0 && !_firstMatchCanBeWeak) {
726:					// when the first match is a weak
727:					// match we discard it
728:					return undefined;
729:				}
730:
731:			} else {
732:				// boost
733:				total += 1 + (simpleMatchCount * (score - 1));
734:				simpleMatchCount = 0;
735:			}
736:
737:		} else {
738:			return undefined;
739:		}
740:	}
741:
742:	total -= column >= 3 ? 9 : column * 3; // late start penalty
743:
744:	// dynamically keep track of the current top score
745:	// and insert the current best score at head, the rest at tail
746:	_matchesCount += 1;
747:	if (total > _topScore) {
748:		_topScore = total;
749:		_topMatch2 = matches;
750:	}
751:}
752:
753://#endregion
754:
755:
756://#region --- graceful ---
757:
758:export function fuzzyScoreGracefulAggressive(pattern: string, lowPattern: string, patternPos: number, word: string, lowWord: string, wordPos: number, firstMatchCanBeWeak: boolean): FuzzyScore | undefined {
759:	return fuzzyScoreWithPermutations(pattern, lowPattern, patternPos, word, lowWord, wordPos, true, firstMatchCanBeWeak);
760:}
761:
762:export function fuzzyScoreGraceful(pattern: string, lowPattern: string, patternPos: number, word: string, lowWord: string, wordPos: number, firstMatchCanBeWeak: boolean): FuzzyScore | undefined {
763:	return fuzzyScoreWithPermutations(pattern, lowPattern, patternPos, word, lowWord, wordPos, false, firstMatchCanBeWeak);
764:}
765:
766:function fuzzyScoreWithPermutations(pattern: string, lowPattern: string, patternPos: number, word: string, lowWord: string, wordPos: number, aggressive: boolean, firstMatchCanBeWeak: boolean): FuzzyScore | undefined {
767:	let top = fuzzyScore(pattern, lowPattern, patternPos, word, lowWord, wordPos, firstMatchCanBeWeak);
768:
769:	if (top && !aggressive) {
770:		// when using the original pattern yield a result we`
771:		// return it unless we are aggressive and try to find
772:		// a better alignment, e.g. `cno` -> `^co^ns^ole` or `^c^o^nsole`.
773:		return top;
774:	}
775:
776:	if (pattern.length >= 3) {
777:		// When the pattern is long enough then try a few (max 7)
778:		// permutations of the pattern to find a better match. The
779:		// permutations only swap neighbouring characters, e.g
780:		// `cnoso` becomes `conso`, `cnsoo`, `cnoos`.
781:		const tries = Math.min(7, pattern.length - 1);
782:		for (let movingPatternPos = patternPos + 1; movingPatternPos < tries; movingPatternPos++) {
783:			const newPattern = nextTypoPermutation(pattern, movingPatternPos);
784:			if (newPattern) {
785:				const candidate = fuzzyScore(newPattern, newPattern.toLowerCase(), patternPos, word, lowWord, wordPos, firstMatchCanBeWeak);
786:				if (candidate) {
787:					candidate[0] -= 3; // permutation penalty
788:					if (!top || candidate[0] > top[0]) {
789:						top = candidate;
790:					}
791:				}
792:			}
793:		}
794:	}
795:
796:	return top;
797:}
798:
799:function nextTypoPermutation(pattern: string, patternPos: number): string | undefined {
800:
801:	if (patternPos + 1 >= pattern.length) {
802:		return undefined;
803:	}
804:
805:	const swap1 = pattern[patternPos];
806:	const swap2 = pattern[patternPos + 1];
807:
808:	if (swap1 === swap2) {
809:		return undefined;
810:	}
811:
812:	return pattern.slice(0, patternPos)
813:		+ swap2
814:		+ swap1
815:		+ pattern.slice(patternPos + 2);
816:}
817:
818://#endregion

~~~

**Result 2**

~~~
exit code 0, 0.2s
190:
191:		filterOk(matchesWords, 'gp', 'Category: Git: Pull', [{ start: 10, end: 11 }, { start: 15, end: 16 }]);
192:		filterOk(matchesWords, 'g p', 'Category: Git: Pull', [{ start: 10, end: 11 }, { start: 13, end: 14 }, { start: 15, end: 16 }]);
193:		filterOk(matchesWords, 'gipu', 'Category: Git: Pull', [{ start: 10, end: 12 }, { start: 15, end: 17 }]);
194:
195:		filterNotOk(matchesWords, 'it', 'Git: Pull');
196:		filterNotOk(matchesWords, 'll', 'Git: Pull');
197:
198:		filterOk(matchesWords, 'git: プル', 'git: プル', [{ start: 0, end: 7 }]);
199:		filterOk(matchesWords, 'git プル', 'git: プル', [{ start: 0, end: 4 }, { start: 5, end: 7 }]);
200:
201:		filterOk(matchesWords, 'öäk', 'Öhm: Älles Klar', [{ start: 0, end: 1 }, { start: 5, end: 6 }, { start: 11, end: 12 }]);
202:
203:		// assert.ok(matchesWords('gipu', 'Category: Git: Pull', true) === null);
204:		// assert.deepEqual(matchesWords('pu', 'Category: Git: Pull', true), [{ start: 15, end: 17 }]);
205:
206:		filterOk(matchesWords, 'bar', 'foo-bar');
207:		filterOk(matchesWords, 'bar test', 'foo-bar test');
208:		filterOk(matchesWords, 'fbt', 'foo-bar test');
209:		filterOk(matchesWords, 'bar test', 'foo-bar (test)');
210:		filterOk(matchesWords, 'foo bar', 'foo (bar)');
211:
212:		filterNotOk(matchesWords, 'bar est', 'foo-bar test');
213:		filterNotOk(matchesWords, 'fo ar', 'foo-bar test');
214:		filterNotOk(matchesWords, 'for', 'foo-bar test');
215:
216:		filterOk(matchesWords, 'foo bar', 'foo-bar');
217:		filterOk(matchesWords, 'foo bar', '123 foo-bar 456');
218:		filterOk(matchesWords, 'foo+bar', 'foo-bar');
219:		filterOk(matchesWords, 'foo-bar', 'foo bar');
220:		filterOk(matchesWords, 'foo:bar', 'foo:bar');
221:	});
222:
223:	function assertMatches(pattern: string, word: string, decoratedWord: string | undefined, filter: FuzzyScorer, opts: { patternPos?: number, wordPos?: number, firstMatchCanBeWeak?: boolean } = {}) {
224:		let r = filter(pattern, pattern.toLowerCase(), opts.patternPos || 0, word, word.toLowerCase(), opts.wordPos || 0, opts.firstMatchCanBeWeak || false);
225:		assert.ok(!decoratedWord === !r);
226:		if (r) {
227:			let matches = createMatches(r);
228:			let actualWord = '';
229:			let pos = 0;
230:			for (const match of matches) {
231:				actualWord += word.substring(pos, match.start);
232:				actualWord += '^' + word.substring(match.start, match.end).split('').join('^');
233:				pos = match.end;
234:			}
235:			actualWord += word.substring(pos);
236:			assert.equal(actualWord, decoratedWord);
237:		}
238:	}
239:
240:	test('fuzzyScore, #23215', function () {
241:		assertMatches('tit', 'win.tit', 'win.^t^i^t', fuzzyScore);
242:		assertMatches('title', 'win.title', 'win.^t^i^t^l^e', fuzzyScore);
243:		assertMatches('WordCla', 'WordCharacterClassifier', '^W^o^r^dCharacter^C^l^assifier', fuzzyScore);
244:		assertMatches('WordCCla', 'WordCharacterClassifier', '^W^o^r^d^Character^C^l^assifier', fuzzyScore);
245:	});
246:
247:	test('fuzzyScore, #23332', function () {
248:		assertMatches('dete', '"editor.quickSuggestionsDelay"', undefined, fuzzyScore);
249:	});
250:
251:	test('fuzzyScore, #23190', function () {
252:		assertMatches('c:\\do', '& \'C:\\Documents and Settings\'', '& \'^C^:^\\^D^ocuments and Settings\'', fuzzyScore);
253:		assertMatches('c:\\do', '& \'c:\\Documents and Settings\'', '& \'^c^:^\\^D^ocuments and Settings\'', fuzzyScore);
254:	});
255:
256:	test('fuzzyScore, #23581', function () {
257:		assertMatches('close', 'css.lint.importStatement', '^css.^lint.imp^ort^Stat^ement', fuzzyScore);
258:		assertMatches('close', 'css.colorDecorators.enable', '^css.co^l^orDecorator^s.^enable', fuzzyScore);
259:		assertMatches('close', 'workbench.quickOpen.closeOnFocusOut', 'workbench.quickOpen.^c^l^o^s^eOnFocusOut', fuzzyScore);
260:		assertTopScore(fuzzyScore, 'close', 2, 'css.lint.importStatement', 'css.colorDecorators.enable', 'workbench.quickOpen.closeOnFocusOut');
261:	});
262:
263:	test('fuzzyScore, #23458', function () {
264:		assertMatches('highlight', 'editorHoverHighlight', 'editorHover^H^i^g^h^l^i^g^h^t', fuzzyScore);
265:		assertMatches('hhighlight', 'editorHoverHighlight', 'editor^Hover^H^i^g^h^l^i^g^h^t', fuzzyScore);
266:		assertMatches('dhhighlight', 'editorHoverHighlight', undefined, fuzzyScore);
267:	});
268:	test('fuzzyScore, #23746', function () {
269:		assertMatches('-moz', '-moz-foo', '^-^m^o^z-foo', fuzzyScore);
270:		assertMatches('moz', '-moz-foo', '-^m^o^z-foo', fuzzyScore);
271:		assertMatches('moz', '-moz-animation', '-^m^o^z-animation', fuzzyScore);
272:		assertMatches('moza', '-moz-animation', '-^m^o^z-^animation', fuzzyScore);
273:	});
274:
275:	test('fuzzyScore', () => {
276:		assertMatches('ab', 'abA', '^a^bA', fuzzyScore);
277:		assertMatches('ccm', 'cacmelCase', '^ca^c^melCase', fuzzyScore);
278:		assertMatches('bti', 'the_black_knight', undefined, fuzzyScore);
279:		assertMatches('ccm', 'camelCase', undefined, fuzzyScore);
280:		assertMatches('cmcm', 'camelCase', undefined, fuzzyScore);
281:		assertMatches('BK', 'the_black_knight', 'the_^black_^knight', fuzzyScore);
282:		assertMatches('KeyboardLayout=', 'KeyboardLayout', undefined, fuzzyScore);
283:		assertMatches('LLL', 'SVisualLoggerLogsList', 'SVisual^Logger^Logs^List', fuzzyScore);
284:		assertMatches('LLLL', 'SVilLoLosLi', undefined, fuzzyScore);
285:		assertMatches('LLLL', 'SVisualLoggerLogsList', undefined, fuzzyScore);
286:		assertMatches('TEdit', 'TextEdit', '^Text^E^d^i^t', fuzzyScore);
287:		assertMatches('TEdit', 'TextEditor', '^Text^E^d^i^tor', fuzzyScore);
288:		assertMatches('TEdit', 'Textedit', '^T^exte^d^i^t', fuzzyScore);
289:		assertMatches('TEdit', 'text_edit', '^text_^e^d^i^t', fuzzyScore);
290:		assertMatches('TEditDit', 'TextEditorDecorationType', '^Text^E^d^i^tor^Decorat^ion^Type', fuzzyScore);
291:		assertMatches('TEdit', 'TextEditorDecorationType', '^Text^E^d^i^torDecorationType', fuzzyScore);
292:		assertMatches('Tedit', 'TextEdit', '^Text^E^d^i^t', fuzzyScore);
293:		assertMatches('ba', '?AB?', undefi
...[5164 characters omitted]...
uzzy IntelliSense matching vs Haxe metadata completion, #26995', function () {
395:		assertMatches('f', ':Foo', ':^Foo', fuzzyScore);
396:		assertMatches('f', ':foo', ':^foo', fuzzyScore);
397:	});
398:
399:	test('Separator only match should not be weak #79558', function () {
400:		assertMatches('.', 'foo.bar', 'foo^.bar', fuzzyScore);
401:	});
402:
403:	test('Cannot set property \'1\' of undefined, #26511', function () {
404:		let word = new Array<void>(123).join('a');
405:		let pattern = new Array<void>(120).join('a');
406:		fuzzyScore(pattern, pattern.toLowerCase(), 0, word, word.toLowerCase(), 0, false);
407:		assert.ok(true); // must not explode
408:	});
409:
410:	test('Vscode 1.12 no longer obeys \'sortText\' in completion items (from language server), #26096', function () {
411:		assertMatches('  ', '  group', undefined, fuzzyScore, { patternPos: 2 });
412:		assertMatches('  g', '  group', '  ^group', fuzzyScore, { patternPos: 2 });
413:		assertMatches('g', '  group', '  ^group', fuzzyScore);
414:		assertMatches('g g', '  groupGroup', undefined, fuzzyScore);
415:		assertMatches('g g', '  group Group', '  ^group^ ^Group', fuzzyScore);
416:		assertMatches(' g g', '  group Group', '  ^group^ ^Group', fuzzyScore, { patternPos: 1 });
417:		assertMatches('zz', 'zzGroup', '^z^zGroup', fuzzyScore);
418:		assertMatches('zzg', 'zzGroup', '^z^z^Group', fuzzyScore);
419:		assertMatches('g', 'zzGroup', 'zz^Group', fuzzyScore);
420:	});
421:
422:	test('patternPos isn\'t working correctly #79815', function () {
423:		assertMatches(':p'.substr(1), 'prop', '^prop', fuzzyScore, { patternPos: 0 });
424:		assertMatches(':p', 'prop', '^prop', fuzzyScore, { patternPos: 1 });
425:		assertMatches(':p', 'prop', undefined, fuzzyScore, { patternPos: 2 });
426:		assertMatches(':p', 'proP', 'pro^P', fuzzyScore, { patternPos: 1, wordPos: 1 });
427:		assertMatches(':p', 'aprop', 'a^prop', fuzzyScore, { patternPos: 1, firstMatchCanBeWeak: true });
428:		assertMatches(':p', 'aprop', undefined, fuzzyScore, { patternPos: 1, firstMatchCanBeWeak: false });
429:	});
430:
431:	function assertTopScore(filter: typeof fuzzyScore, pattern: string, expected: number, ...words: string[]) {
432:		let topScore = -(100 * 10);
433:		let topIdx = 0;
434:		for (let i = 0; i < words.length; i++) {
435:			const word = words[i];
436:			const m = filter(pattern, pattern.toLowerCase(), 0, word, word.toLowerCase(), 0, false);
437:			if (m) {
438:				const [score] = m;
439:				if (score > topScore) {
440:					topScore = score;
441:					topIdx = i;
442:				}
443:			}
444:		}
445:		assert.equal(topIdx, expected, `${pattern} -> actual=${words[topIdx]} <> expected=${words[expected]}`);
446:	}
447:
448:	test('topScore - fuzzyScore', function () {
449:
450:		assertTopScore(fuzzyScore, 'cons', 2, 'ArrayBufferConstructor', 'Console', 'console');
451:		assertTopScore(fuzzyScore, 'Foo', 1, 'foo', 'Foo', 'foo');
452:
453:		// #24904
454:		assertTopScore(fuzzyScore, 'onMess', 1, 'onmessage', 'onMessage', 'onThisMegaEscape');
455:
456:		assertTopScore(fuzzyScore, 'CC', 1, 'camelCase', 'CamelCase');
457:		assertTopScore(fuzzyScore, 'cC', 0, 'camelCase', 'CamelCase');
458:		// assertTopScore(fuzzyScore, 'cC', 1, 'ccfoo', 'camelCase');
459:		// assertTopScore(fuzzyScore, 'cC', 1, 'ccfoo', 'camelCase', 'foo-cC-bar');
460:
461:		// issue #17836
462:		// assertTopScore(fuzzyScore, 'TEdit', 1, 'TextEditorDecorationType', 'TextEdit', 'TextEditor');
463:		assertTopScore(fuzzyScore, 'p', 4, 'parse', 'posix', 'pafdsa', 'path', 'p');
464:		assertTopScore(fuzzyScore, 'pa', 0, 'parse', 'pafdsa', 'path');
465:
466:		// issue #14583
467:		assertTopScore(fuzzyScore, 'log', 3, 'HTMLOptGroupElement', 'ScrollLogicalPosition', 'SVGFEMorphologyElement', 'log', 'logger');
468:		assertTopScore(fuzzyScore, 'e', 2, 'AbstractWorker', 'ActiveXObject', 'else');
469:
470:		// issue #14446
471:		assertTopScore(fuzzyScore, 'workbench.sideb', 1, 'workbench.editor.defaultSideBySideLayout', 'workbench.sideBar.location');
472:
473:		// issue #11423
474:		assertTopScore(fuzzyScore, 'editor.r', 2, 'diffEditor.renderSideBySide', 'editor.overviewRulerlanes', 'editor.renderControlCharacter', 'editor.renderWhitespace');
475:		// assertTopScore(fuzzyScore, 'editor.R', 1, 'diffEditor.renderSideBySide', 'editor.overviewRulerlanes', 'editor.renderControlCharacter', 'editor.renderWhitespace');
476:		// assertTopScore(fuzzyScore, 'Editor.r', 0, 'diffEditor.renderSideBySide', 'editor.overviewRulerlanes', 'editor.renderControlCharacter', 'editor.renderWhitespace');
477:
478:		assertTopScore(fuzzyScore, '-mo', 1, '-ms-ime-mode', '-moz-columns');
479:		// // dupe, issue #14861
480:		assertTopScore(fuzzyScore, 'convertModelPosition', 0, 'convertModelPositionToViewPosition', 'convertViewToModelPosition');
481:		// // dupe, issue #14942
482:		assertTopScore(fuzzyScore, 'is', 0, 'isValidViewletId', 'import statement');
483:
484:		assertTopScore(fuzzyScore, 'title', 1, 'files.trimTrailingWhitespace', 'window.title');
485:
486:		assertTopScore(fuzzyScore, 'const', 1, 'constructor', 'const', 'cuOnstrul');
487:	});
488:
489:	test('Unexpected suggestion scoring, #28791', function () {
490:		assertTopScore(fuzzyScore, '_lines', 1, '_lineStarts', '_lines');
491:		assertTopScore(fuzzyScore, '_lines', 1, '_lineS', '_lines');
492:		assertTopScore(fuzzyScore, '_lineS', 0, '_lineS', '_lines');
493:	});
494:
495:	test('HTML closing tag proposal filtered out #38880', function () {
496:		assertMatches('\t\t<', '\t\t</body>', '^\t^\t^</body>', fuzzyScore, { patternPos: 0 });
497:		assertMatches('\t\t<', '\t\t</body>', '\t\t^</body>', fuzzyScore, { patternPos: 2 });
498:		assertMatches('\t<', '\t</body>', '\t^</body>', fuzzyScore, { patternPos: 1 });
499:	});
500:
501:	test('fuzzyScoreGraceful', () => {
502:
503:		assertMatches('rlut', 'result', undefined, fuzzyScore);
504:		assertMatches('rlut', 'result', '^res^u^l^t', fuzzyScoreGraceful);
505:
506:		assertMatches('cno', 'console', '^co^ns^ole', fuzzyScore);
507:		assertMatches('cno', 'console', '^co^ns^ole', fuzzyScoreGraceful);
508:		assertMatches('cno', 'console', '^c^o^nsole', fuzzyScoreGracefulAggressive);
509:		assertMatches('cno', 'co_new', '^c^o_^new', fuzzyScoreGraceful);
510:		assertMatches('cno', 'co_new', '^c^o_^new', fuzzyScoreGracefulAggressive);
511:	});
512:
513:	test('List highlight filter: Not all characters from match are highlighterd #66923', () => {
514:		assertMatches('foo', 'barbarbarbarbarbarbarbarbarbarbarbarbarbarbarbar_foo', 'barbarbarbarbarbarbarbarbarbarbarbarbarbarbarbar_^f^o^o', fuzzyScore);
515:	});
516:
517:	test('Autocompletion is matched against truncated filterText to 54 characters #74133', () => {
518:		assertMatches(
519:			'foo',
520:			'ffffffffffffffffffffffffffffbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbar_foo',
521:			'ffffffffffffffffffffffffffffbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbar_^f^o^o',
522:			fuzzyScore
523:		);
524:		assertMatches(
525:			'foo',
526:			'Gffffffffffffffffffffffffffffbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbarbar_foo',
527:			undefined,
528:			fuzzyScore
529:		);
530:	});
531:
532:	test('"Go to Symbol" with the exact method name doesn\'t work as expected #84787', function () {
533:		const match = fuzzyScore(':get', ':get', 1, 'get', 'get', 0, true);
534:		assert.ok(Boolean(match));
535:	});
536:
537:	test('Suggestion is not highlighted #85826', function () {
538:		assertMatches('SemanticTokens', 'SemanticTokensEdits', '^S^e^m^a^n^t^i^c^T^o^k^e^n^sEdits', fuzzyScore);
539:		assertMatches('SemanticTokens', 'SemanticTokensEdits', '^S^e^m^a^n^t^i^c^T^o^k^e^n^sEdits', fuzzyScoreGracefulAggressive);
540:	});
541:});
src/vs/editor/contrib/quickAccess/gotoSymbolQuickAccess.ts
src/vs/editor/contrib/suggest/completionModel.ts
src/vs/editor/contrib/suggest/suggestWidgetRenderer.ts
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts
src/vs/base/parts/quickinput/common/quickInput.ts
src/vs/base/browser/ui/tree/abstractTree.ts
src/vs/base/common/filters.ts
src/vs/base/common/fuzzyScorer.ts
src/vs/base/test/common/filters.perf.test.ts
src/vs/base/test/common/fuzzyScorer.test.ts
src/vs/base/test/common/filters.test.ts
src/vs/workbench/services/search/node/rawSearchService.ts
src/vs/workbench/services/search/node/fileSearch.ts
src/vs/workbench/browser/parts/editor/editorQuickAccess.ts
src/vs/workbench/browser/parts/editor/breadcrumbsPicker.ts
src/vs/workbench/browser/parts/views/treeView.ts
src/vs/workbench/contrib/scm/browser/scmViewPane.ts
src/vs/workbench/contrib/bulkEdit/browser/preview/bulkEditTree.ts
src/vs/workbench/contrib/files/browser/views/explorerViewer.ts
src/vs/workbench/contrib/codeEditor/browser/quickaccess/gotoSymbolQuickAccess.ts
src/vs/workbench/contrib/codeEditor/browser/outline/documentSymbolsTree.ts
src/vs/workbench/contrib/callHierarchy/browser/callHierarchyTree.ts
src/vs/workbench/contrib/notebook/browser/contrib/outline/notebookOutline.ts
src/vs/workbench/contrib/timeline/browser/timelinePane.ts
src/vs/workbench/contrib/debug/browser/variablesView.ts
src/vs/workbench/contrib/debug/browser/callStackView.ts
src/vs/workbench/contrib/debug/browser/loadedScriptsView.ts
src/vs/workbench/contrib/debug/browser/replViewer.ts
src/vs/workbench/contrib/debug/browser/baseDebugView.ts
src/vs/workbench/contrib/search/browser/anythingQuickAccess.ts
src/vs/workbench/contrib/search/browser/symbolsQuickAccess.ts
src/vs/workbench/contrib/search/common/searchModel.ts
src/vs/workbench/test/browser/api/extHostDocumentData.test.perf-data.ts
12:    "test": "mocha",
13:    "test-browser": "node test/unit/browser/index.js",
30:    "mocha": "mocha test/unit/node/all.js --delay",
102:    "@types/mocha": "^8.2.0",
171:    "mocha": "^8.2.1",
172:    "mocha-junit-reporter": "^2.0.0",
173:    "mocha-multi-reporters": "^1.5.1",
test/unit:
README.md
assert.js
browser
coverage.js
electron
node

~~~

#### 3. bash

~~~
cd /testbed; sed -n 275,410p src/vs/base/test/common/filters.test.ts; git log --oneline -15 -- src/vs/base/common/filters.ts src/vs/base/test/common/filters.test.ts; sed -n 300,370p src/vs/base/common/filters.ts; cat test/unit/node/all.js | head -120; ls node_modules/.bin | grep -E "tsc|mocha|ts-node|esbuild|gulp"; ls; ls out | head; git diff package.json
~~~

**Result 3**

~~~
exit code 0, 0.7s
	test('fuzzyScore', () => {
		assertMatches('ab', 'abA', '^a^bA', fuzzyScore);
		assertMatches('ccm', 'cacmelCase', '^ca^c^melCase', fuzzyScore);
		assertMatches('bti', 'the_black_knight', undefined, fuzzyScore);
		assertMatches('ccm', 'camelCase', undefined, fuzzyScore);
		assertMatches('cmcm', 'camelCase', undefined, fuzzyScore);
		assertMatches('BK', 'the_black_knight', 'the_^black_^knight', fuzzyScore);
		assertMatches('KeyboardLayout=', 'KeyboardLayout', undefined, fuzzyScore);
		assertMatches('LLL', 'SVisualLoggerLogsList', 'SVisual^Logger^Logs^List', fuzzyScore);
		assertMatches('LLLL', 'SVilLoLosLi', undefined, fuzzyScore);
		assertMatches('LLLL', 'SVisualLoggerLogsList', undefined, fuzzyScore);
		assertMatches('TEdit', 'TextEdit', '^Text^E^d^i^t', fuzzyScore);
		assertMatches('TEdit', 'TextEditor', '^Text^E^d^i^tor', fuzzyScore);
		assertMatches('TEdit', 'Textedit', '^T^exte^d^i^t', fuzzyScore);
		assertMatches('TEdit', 'text_edit', '^text_^e^d^i^t', fuzzyScore);
		assertMatches('TEditDit', 'TextEditorDecorationType', '^Text^E^d^i^tor^Decorat^ion^Type', fuzzyScore);
		assertMatches('TEdit', 'TextEditorDecorationType', '^Text^E^d^i^torDecorationType', fuzzyScore);
		assertMatches('Tedit', 'TextEdit', '^Text^E^d^i^t', fuzzyScore);
		assertMatches('ba', '?AB?', undefined, fuzzyScore);
		assertMatches('bkn', 'the_black_knight', 'the_^black_^k^night', fuzzyScore);
		assertMatches('bt', 'the_black_knight', 'the_^black_knigh^t', fuzzyScore);
		assertMatches('ccm', 'camelCasecm', '^camel^Casec^m', fuzzyScore);
		assertMatches('fdm', 'findModel', '^fin^d^Model', fuzzyScore);
		assertMatches('fob', 'foobar', '^f^oo^bar', fuzzyScore);
		assertMatches('fobz', 'foobar', undefined, fuzzyScore);
		assertMatches('foobar', 'foobar', '^f^o^o^b^a^r', fuzzyScore);
		assertMatches('form', 'editor.formatOnSave', 'editor.^f^o^r^matOnSave', fuzzyScore);
		assertMatches('g p', 'Git: Pull', '^Git:^ ^Pull', fuzzyScore);
		assertMatches('g p', 'Git: Pull', '^Git:^ ^Pull', fuzzyScore);
		assertMatches('gip', 'Git: Pull', '^G^it: ^Pull', fuzzyScore);
		assertMatches('gip', 'Git: Pull', '^G^it: ^Pull', fuzzyScore);
		assertMatches('gp', 'Git: Pull', '^Git: ^Pull', fuzzyScore);
		assertMatches('gp', 'Git_Git_Pull', '^Git_Git_^Pull', fuzzyScore);
		assertMatches('is', 'ImportStatement', '^Import^Statement', fuzzyScore);
		assertMatches('is', 'isValid', '^i^sValid', fuzzyScore);
		assertMatches('lowrd', 'lowWord', '^l^o^wWo^r^d', fuzzyScore);
		assertMatches('myvable', 'myvariable', '^m^y^v^aria^b^l^e', fuzzyScore);
		assertMatches('no', '', undefined, fuzzyScore);
		assertMatches('no', 'match', undefined, fuzzyScore);
		assertMatches('ob', 'foobar', undefined, fuzzyScore);
		assertMatches('sl', 'SVisualLoggerLogsList', '^SVisual^LoggerLogsList', fuzzyScore);
		assertMatches('sllll', 'SVisualLoggerLogsList', '^SVisua^l^Logger^Logs^List', fuzzyScore);
		assertMatches('Three', 'HTMLHRElement', undefined, fuzzyScore);
		assertMatches('Three', 'Three', '^T^h^r^e^e', fuzzyScore);
		assertMatches('fo', 'barfoo', undefined, fuzzyScore);
		assertMatches('fo', 'bar_foo', 'bar_^f^oo', fuzzyScore);
		assertMatches('fo', 'bar_Foo', 'bar_^F^oo', fuzzyScore);
		assertMatches('fo', 'bar foo', 'bar ^f^oo', fuzzyScore);
		assertMatches('fo', 'bar.foo', 'bar.^f^oo', fuzzyScore);
		assertMatches('fo', 'bar/foo', 'bar/^f^oo', fuzzyScore);
		assertMatches('fo', 'bar\\foo', 'bar\\^f^oo', fuzzyScore);
	});

	test('fuzzyScore (first match can be weak)', function () {

		assertMatches('Three', 'HTMLHRElement', 'H^TML^H^R^El^ement', fuzzyScore, { firstMatchCanBeWeak: true });
		assertMatches('tor', 'constructor', 'construc^t^o^r', fuzzyScore, { firstMatchCanBeWeak: true });
		assertMatches('ur', 'constructor', 'constr^ucto^r', fuzzyScore, { firstMatchCanBeWeak: true });
		assertTopScore(fuzzyScore, 'tor', 2, 'constructor', 'Thor', 'cTor');
	});

	test('fuzzyScore, many matches', function () {

		assertMatches(
			'aaaaaa',
			'aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa',
			'^a^a^a^a^a^aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa',
			fuzzyScore
		);
	});

	test('Freeze when fjfj -> jfjf, https://github.com/microsoft/vscode/issues/91807', function () {
		assertMatches(
			'jfjfj',
			'fjfjfjfjfjfjfjfjfjfjfj',
			undefined, fuzzyScore
		);
		assertMatches(
			'jfjfjfjfjfjfjfjfjfj',
			'fjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfj',
			undefined, fuzzyScore
		);
		assertMatches(
			'jfjfjfjfjfjfjfjfjfjjfjfjfjfjfjfjfjfjfjjfjfjfjfjfjfjfjfjfjjfjfjfjfjfjfjfjfjfjjfjfjfjfjfjfjfjfjfjjfjfjfjfjfjfjfjfjfj',
			'fjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfj',
			undefined, fuzzyScore
		);
		assertMatches(
			'jfjfjfjfjfjfjfjfjfj',
			'fJfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfj',
			'f^J^f^j^f^j^f^j^f^j^f^j^f^j^f^j^f^j^f^jfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfj', // strong match
			fuzzyScore
		);
		assertMatches(
			'jfjfjfjfjfjfjfjfjfj',
			'fjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfj',
			'f^j^f^j^f^j^f^j^f^j^f^j^f^j^f^j^f^j^f^jfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfjfj', // any match
			fuzzyScore, { firstMatchCanBeWeak: true }
		);
	});

	test('fuzzyScore, issue #26423', function () {

		assertMatches('baba', 'abababab', undefined, fuzzyScore);

		assertMatches(
			'fsfsfs',
			'dsafdsafdsafdsafdsafdsafdsafasdfdsa',
			undefined,
			fuzzyScore
		);
		assertMatches(
			'fsfsfsfsfsfsfsf',
			'dsafdsafdsafdsafdsafdsafdsafasdfdsafdsafdsafdsafdsfdsafdsfdfdfasdnfdsajfndsjnafjndsajlknfdsa',
			undefined,
			fuzzyScore
		);
	});

	test('Fuzzy IntelliSense matching vs Haxe metadata completion, #26995', function () {
		assertMatches('f', ':Foo', ':^Foo', fuzzyScore);
		assertMatches('f', ':foo', ':^foo', fuzzyScore);
	});

	test('Separator only match should not be weak #79558', function () {
		assertMatches('.', 'foo.bar', 'foo^.bar', fuzzyScore);
	});

	test('Cannot set property \'1\' of undefined, #26511', function () {
		let word = new Array<void>(123).join('a');
		let pattern = new Array<void>(120).join('a');
		fuzzyScore(pattern, pattern.toLowerCase(), 0, word, word.toLowerCase(), 0, false);
		assert.ok(true); // must not explode
	});

	test('Vscode 1.12 no longer obeys \'sortText\' in completion items (from language server), #26096', function () {
e8760a5d6c Fix capitalization of GitHub org
696dca786a fix #96256
4711909afc Emoji handling in new Quick Pick (fix #95312)
0c25f5a737 early check for strong first matches, helps with https://github.com/microsoft/vscode/issues/91807
be64126a74 quick access - wrap up goto symbol
21dc660542 Fix TS 3.8 formatting
150f4b20e3 unit test for #85826
e97c0c2070 fix #84787
f0d7286ac1 fix #79815
1126817364 simple change for #79815
acb6d62091 fix #79558
c8e219f1a1 up fuzzy score limit to 128, #74133
b51019b550 debt - remove duplicated code
c61bf317af Space in command palette should match - Fix #74523
b6476d6c09 bring back anyScore but make it more strict (== easer to understand), #74203
function _matchesWords(word: string, target: string, i: number, j: number, contiguous: boolean): IMatch[] | null {
	if (i === word.length) {
		return [];
	} else if (j === target.length) {
		return null;
	} else if (!charactersMatch(word.charCodeAt(i), target.charCodeAt(j))) {
		return null;
	} else {
		let result: IMatch[] | null = null;
		let nextWordIndex = j + 1;
		result = _matchesWords(word, target, i + 1, j + 1, contiguous);
		if (!contiguous) {
			while (!result && (nextWordIndex = nextWord(target, nextWordIndex)) < target.length) {
				result = _matchesWords(word, target, i + 1, nextWordIndex, contiguous);
				nextWordIndex++;
			}
		}
		return result === null ? null : join({ start: j, end: j + 1 }, result);
	}
}

function nextWord(word: string, start: number): number {
	for (let i = start; i < word.length; i++) {
		if (isWordSeparator(word.charCodeAt(i)) ||
			(i > 0 && isWordSeparator(word.charCodeAt(i - 1)))) {
			return i;
		}
	}
	return word.length;
}

// Fuzzy

const fuzzyContiguousFilter = or(matchesPrefix, matchesCamelCase, matchesContiguousSubString);
const fuzzySeparateFilter = or(matchesPrefix, matchesCamelCase, matchesSubString);
const fuzzyRegExpCache = new LRUCache<string, RegExp>(10000); // bounded to 10000 elements

export function matchesFuzzy(word: string, wordToMatchAgainst: string, enableSeparateSubstringMatching = false): IMatch[] | null {
	if (typeof word !== 'string' || typeof wordToMatchAgainst !== 'string') {
		return null; // return early for invalid input
	}

	// Form RegExp for wildcard matches
	let regexp = fuzzyRegExpCache.get(word);
	if (!regexp) {
		regexp = new RegExp(strings.convertSimple2RegExpPattern(word), 'i');
		fuzzyRegExpCache.set(word, regexp);
	}

	// RegExp Filter
	const match = regexp.exec(wordToMatchAgainst);
	if (match) {
		return [{ start: match.index, end: match.index + match[0].length }];
	}

	// Default Filter
	return enableSeparateSubstringMatching ? fuzzySeparateFilter(word, wordToMatchAgainst) : fuzzyContiguousFilter(word, wordToMatchAgainst);
}

/**
 * Match pattern againt word in a fuzzy way. As in IntelliSense and faster and more
 * powerfull than `matchesFuzzy`
 */
export function matchesFuzzy2(pattern: string, word: string): IMatch[] | null {
	const score = fuzzyScore(pattern, pattern.toLowerCase(), 0, word, word.toLowerCase(), 0, true);
	return score ? createMatches(score) : null;
}

export function anyScore(pattern: string, lowPattern: string, _patternPos: number, word: string, lowWord: string, _wordPos: number): FuzzyScore {
	const result = fuzzyScore(pattern, lowPattern, 0, word, lowWord, 0, true);
	if (result) {
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

/*eslint-env mocha*/
/*global define,run*/

const assert = require('assert');
const path = require('path');
const glob = require('glob');
const jsdom = require('jsdom-no-contextify');
const TEST_GLOB = '**/test/**/*.test.js';
const coverage = require('../coverage');

const optimist = require('optimist')
	.usage('Run the Code tests. All mocha options apply.')
	.describe('build', 'Run from out-build').boolean('build')
	.describe('run', 'Run a single file').string('run')
	.describe('coverage', 'Generate a coverage report').boolean('coverage')
	.describe('browser', 'Run tests in a browser').boolean('browser')
	.alias('h', 'help').boolean('h')
	.describe('h', 'Show help');

const argv = optimist.argv;

if (argv.help) {
	optimist.showHelp();
	process.exit(1);
}

const REPO_ROOT = path.join(__dirname, '../../../');
const out = argv.build ? 'out-build' : 'out';
const loader = require(`../../../${out}/vs/loader`);
const src = path.join(REPO_ROOT, out);

function main() {
	process.on('uncaughtException', function (e) {
		console.error(e.stack || e);
	});

	const loaderConfig = {
		nodeRequire: require,
		nodeMain: __filename,
		baseUrl: path.join(REPO_ROOT, 'src'),
		paths: {
			'vs/css': '../test/unit/node/css.mock',
			'vs': `../${out}/vs`,
			'lib': `../${out}/lib`,
			'bootstrap-fork': `../${out}/bootstrap-fork`
		},
		catchError: true
	};

	if (argv.coverage) {
		coverage.initialize(loaderConfig);

		process.on('exit', function (code) {
			if (code !== 0) {
				return;
			}
			coverage.createReport(argv.run || argv.runGlob);
		});
	}

	loader.config(loaderConfig);

	global.define = loader;
	global.document = jsdom.jsdom('<!doctype html><html><body></body></html>');
	global.self = global.window = global.document.parentWindow;

	global.Element = global.window.Element;
	global.HTMLElement = global.window.HTMLElement;
	global.Node = global.window.Node;
	global.navigator = global.window.navigator;
	global.XMLHttpRequest = global.window.XMLHttpRequest;

	let didErr = false;
	const write = process.stderr.write;
	process.stderr.write = function (data) {
		didErr = didErr || !!data;
		write.apply(process.stderr, arguments);
	};

	let loadFunc = null;

	if (argv.runGlob) {
		loadFunc = (cb) => {
			const doRun = tests => {
				const modulesToLoad = tests.map(test => {
					if (path.isAbsolute(test)) {
						test = path.relative(src, path.resolve(test));
					}

					return test.replace(/(\.js)|(\.d\.ts)|(\.js\.map)$/, '');
				});
				define(modulesToLoad, () => cb(null), cb);
			};

			glob(argv.runGlob, { cwd: src }, function (err, files) { doRun(files); });
		};
	} else if (argv.run) {
		const tests = (typeof argv.run === 'string') ? [argv.run] : argv.run;
		const modulesToLoad = tests.map(function (test) {
			test = test.replace(/^src/, 'out');
			test = test.replace(/\.ts$/, '.js');
			return path.relative(src, path.resolve(test)).replace(/(\.js)|(\.js\.map)$/, '').replace(/\\/g, '/');
		});
		loadFunc = (cb) => {
			define(modulesToLoad, () => cb(null), cb);
		};
	} else {
		loadFunc = (cb) => {
			glob(TEST_GLOB, { cwd: src }, function (err, files) {
				const modulesToLoad = files.map(function (file) {
					return file.replace(/\.js$/, '');
				});
				define(modulesToLoad, function () { cb(null); }, cb);
			});
		};
_mocha
gulp
mocha
tsc
CONTRIBUTING.md
LICENSE.txt
README.md
ThirdPartyNotices.txt
azure-pipelines.yml
build
cglicenses.json
cgmanifest.json
extensions
gulpfile.js
node_modules
package.json
product.json
remote
resources
scripts
src
test
tsfmt.json
yarn.lock
/bin/ls: cannot access 'out': No such file or directory
diff --git a/package.json b/package.json
index 51af24174d..333853aab3 100644
--- a/package.json
+++ b/package.json
@@ -132,7 +132,7 @@
     "github-releases": "^0.4.1",
     "glob": "^5.0.13",
     "gulp": "^4.0.0",
-    "gulp-atom-electron": "^1.22.0",
+    "gulp-atom-electron": "1.30.1",
     "gulp-azure-storage": "^0.11.1",
     "gulp-bom": "^1.0.0",
     "gulp-buffer": "0.0.2",
@@ -215,4 +215,4 @@
     "windows-mutex": "0.3.0",
     "windows-process-tree": "0.2.4"
   }
-}
+}
\ No newline at end of file

~~~

#### 4. bash

~~~
cd /testbed; grep -rnE "FuzzyScore\b|createMatches|anyScore|fuzzyScore\w*\(" src --include=*.ts | grep -v "base/test/common/filters\|fuzzyScorer" ; cat src/vs/editor/contrib/suggest/completionModel.ts; sed -n 150,230p src/vs/editor/contrib/suggest/suggestWidgetRenderer.ts; ls src/vs/editor/contrib/suggest/test
~~~

**Result 4**

~~~
exit code 0, 0.3s
src/vs/editor/contrib/suggest/completionModel.ts:6:import { fuzzyScore, fuzzyScoreGracefulAggressive, FuzzyScorer, FuzzyScore, anyScore } from 'vs/base/common/filters';
src/vs/editor/contrib/suggest/completionModel.ts:189:				item.score = FuzzyScore.Default;
src/vs/editor/contrib/suggest/completionModel.ts:207:					item.score = FuzzyScore.Default;
src/vs/editor/contrib/suggest/completionModel.ts:224:						item.score = anyScore(word, wordLow, wordPos, textLabel, item.labelLow, 0);
src/vs/editor/contrib/suggest/suggest.ts:15:import { FuzzyScore } from 'vs/base/common/filters';
src/vs/editor/contrib/suggest/suggest.ts:59:	score: FuzzyScore = FuzzyScore.Default;
src/vs/editor/contrib/suggest/suggestWidgetRenderer.ts:7:import { createMatches } from 'vs/base/common/filters';
src/vs/editor/contrib/suggest/suggestWidgetRenderer.ts:172:			matches: createMatches(element.score)
src/vs/editor/contrib/gotoSymbol/peek/referencesWidget.ts:33:import { FuzzyScore } from 'vs/base/common/filters';
src/vs/editor/contrib/gotoSymbol/peek/referencesWidget.ts:188:class ReferencesTree extends WorkbenchAsyncDataTree<ReferencesModel | FileReferences, TreeElement, FuzzyScore> { }
src/vs/editor/contrib/gotoSymbol/peek/referencesWidget.ts:317:		const treeOptions: IWorkbenchAsyncDataTreeOptions<TreeElement, FuzzyScore> = {
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:24:import { FuzzyScore, createMatches, IMatch } from 'vs/base/common/filters';
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:143:export class FileReferencesRenderer implements ITreeRenderer<FileReferences, FuzzyScore, FileReferencesTemplate> {
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:154:	renderElement(node: ITreeNode<FileReferences, FuzzyScore>, index: number, template: FileReferencesTemplate): void {
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:155:		template.set(node.element, createMatches(node.filterData));
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:173:	set(element: OneReference, score?: FuzzyScore): void {
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:182:			if (score && !FuzzyScore.isDefault(score)) {
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:184:				this.label.set(value, createMatches(score));
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:193:export class OneReferenceRenderer implements ITreeRenderer<OneReference, FuzzyScore, OneReferenceTemplate> {
src/vs/editor/contrib/gotoSymbol/peek/referencesTree.ts:202:	renderElement(node: ITreeNode<OneReference, FuzzyScore>, index: number, templateData: OneReferenceTemplate): void {
src/vs/base/browser/ui/tree/abstractTree.ts:20:import { fuzzyScore, FuzzyScore } from 'vs/base/common/filters';
src/vs/base/browser/ui/tree/abstractTree.ts:518:export type LabelFuzzyScore = { label: string; score: FuzzyScore };
src/vs/base/browser/ui/tree/abstractTree.ts:520:class TypeFilter<T> implements ITreeFilter<T, FuzzyScore | LabelFuzzyScore>, IDisposable {
src/vs/base/browser/ui/tree/abstractTree.ts:538:		private _filter?: ITreeFilter<T, FuzzyScore>
src/vs/base/browser/ui/tree/abstractTree.ts:543:	filter(element: T, parentVisibility: TreeVisibility): TreeFilterResult<FuzzyScore | LabelFuzzyScore> {
src/vs/base/browser/ui/tree/abstractTree.ts:570:			return { data: FuzzyScore.Default, visibility: true };
src/vs/base/browser/ui/tree/abstractTree.ts:579:				return { data: FuzzyScore.Default, visibility: true };
src/vs/base/browser/ui/tree/abstractTree.ts:582:			const score = fuzzyScore(this._pattern, this._lowercasePattern, 0, labelStr, labelStr.toLowerCase(), 0, true);
src/vs/base/browser/ui/tree/abstractTree.ts:594:			return { data: FuzzyScore.Default, visibility: true };
src/vs/base/browser/ui/tree/abstractTree.ts:777:			this.tree.focusNext(0, true, undefined, node => !FuzzyScore.isDefault(node.filterData as any as FuzzyScore));
src/vs/base/browser/ui/tree/abstractTree.ts:914:		return !FuzzyScore.isDefault(node.filterData as any as FuzzyScore);
src/vs/base/browser/ui/tree/abstractTree.ts:1293:			filter = new TypeFilter(this, _options.keyboardNavigationLabelProvider, _options.filter as any as ITreeFilter<T, FuzzyScore>);
src/vs/base/common/filters.ts:364:	const score = fuzzyScore(pattern, pattern.toLowerCase(), 0, word, word.toLowerCase(), 0, true);
src/vs/base/common/filters.ts:365:	return score ? createMatches(score) : null;
src/vs/base/common/filters.ts:368:export function anyScore(pattern: string, lowPattern: string, _patternPos: number, word: string, lowWord: string, _wordPos: number): FuzzyScore {
src/vs/base/common/filters.ts:369:	const result = fuzzyScore(pattern, lowPattern, 0, word, lowWord, 0, true);
src/vs/base/common/filters.ts:395:export function createMatches(score: undefined | FuzzyScore): IMatch[] {
src/vs/base/common/filters.ts:524:export type FuzzyScore = [number, number, number];
src/vs/base/common/filters.ts:526:export namespace FuzzyScore {
src/vs/base/common/filters.ts:532:	export function isDefault(score?: FuzzyScore): score is [-100, 0, 0] {
src/vs/base/common/filters.ts:538:	(pattern: string, lowPattern: string, patternPos: number, word: string, lowWord: string, wordPos: number, firstMatchCanBeWeak: boolean): FuzzyScore | undefined;
src/vs/base/common/filters.ts:541:export function fuzzyScore(pattern: string, patternLow: string, patternStart: number, word: string, wordLow: string, wordStart: number, firstMatchCanBeWeak: boolean): FuzzyScore | undefined {
src/vs/base/common/filters.ts:758:export function fuzzyScoreGracefulAggressive(pattern: string, lowPattern: string, patternPos: number, word: string, lowWord: string, wordPos: number, firstMatchCanBeWeak: boolean): FuzzyScore | undefined {
src/vs/base/common/filters.ts:759:	return fuzzyScoreWithPermutations(pattern, lowPattern, patternPos, word, lowWord, wordPos, true, firstMatchCanBeWeak);
src/vs/base/common/filters.ts:762:export function fuzzyScoreGraceful(pattern: string, lowPattern: string, patternPos: number, word: string, lowWord: string, wordPos: n
...[38187 characters omitted]...
): Set<CompletionItemProvider> {
		this._ensureCachedState();
		const result = new Set<CompletionItemProvider>();
		for (let [provider, incomplete] of this._providerInfo!) {
			if (incomplete) {
				result.add(provider);
			}
		}
		return result;
	}

	adopt(except: Set<CompletionItemProvider>): CompletionItem[] {
		let res: CompletionItem[] = [];
		for (let i = 0; i < this._items.length;) {
			if (!except.has(this._items[i].provider)) {
				res.push(this._items[i]);

				// unordered removed
				this._items[i] = this._items[this._items.length - 1];
				this._items.pop();
			} else {
				// continue with next item
				i++;
			}
		}
		this._refilterKind = Refilter.All;
		return res;
	}

	get stats(): ICompletionStats {
		this._ensureCachedState();
		return this._stats!;
	}

	private _ensureCachedState(): void {
		if (this._refilterKind !== Refilter.Nothing) {
			this._createCachedState();
		}
	}

	private _createCachedState(): void {

		this._providerInfo = new Map();

		const labelLengths: number[] = [];

		const { leadingLineContent, characterCountDelta } = this._lineContext;
		let word = '';
		let wordLow = '';

		// incrementally filter less
		const source = this._refilterKind === Refilter.All ? this._items : this._filteredItems!;
		const target: StrictCompletionItem[] = [];

		// picks a score function based on the number of
		// items that we have to score/filter and based on the
		// user-configuration
		const scoreFn: FuzzyScorer = (!this._options.filterGraceful || source.length > 2000) ? fuzzyScore : fuzzyScoreGracefulAggressive;

		for (let i = 0; i < source.length; i++) {

			const item = source[i];

			if (item.isInvalid) {
				continue; // SKIP invalid items
			}

			// collect all support, know if their result is incomplete
			this._providerInfo.set(item.provider, Boolean(item.container.incomplete));

			// 'word' is that remainder of the current line that we
			// filter and score against. In theory each suggestion uses a
			// different word, but in practice not - that's why we cache
			const overwriteBefore = item.position.column - item.editStart.column;
			const wordLen = overwriteBefore + characterCountDelta - (item.position.column - this._column);
			if (word.length !== wordLen) {
				word = wordLen === 0 ? '' : leadingLineContent.slice(-wordLen);
				wordLow = word.toLowerCase();
			}

			const textLabel = typeof item.completion.label === 'string' ? item.completion.label : item.completion.label.name;

			// remember the word against which this item was
			// scored
			item.word = word;

			if (wordLen === 0) {
				// when there is nothing to score against, don't
				// event try to do. Use a const rank and rely on
				// the fallback-sort using the initial sort order.
				// use a score of `-100` because that is out of the
				// bound of values `fuzzyScore` will return
				item.score = FuzzyScore.Default;

			} else {
				// skip word characters that are whitespace until
				// we have hit the replace range (overwriteBefore)
				let wordPos = 0;
				while (wordPos < overwriteBefore) {
					const ch = word.charCodeAt(wordPos);
					if (ch === CharCode.Space || ch === CharCode.Tab) {
						wordPos += 1;
					} else {
						break;
					}
				}

				if (wordPos >= wordLen) {
					// the wordPos at which scoring starts is the whole word
					// and therefore the same rules as not having a word apply
					item.score = FuzzyScore.Default;

				} else if (typeof item.completion.filterText === 'string') {
					// when there is a `filterText` it must match the `word`.
					// if it matches we check with the label to compute highlights
					// and if that doesn't yield a result we have no highlights,
					// despite having the match
					let match = scoreFn(word, wordLow, wordPos, item.completion.filterText, item.filterTextLow!, 0, false);
					if (!match) {
						continue; // NO match
					}
					if (compareIgnoreCase(item.completion.filterText, textLabel) === 0) {
						// filterText and label are actually the same -> use good highlights
						item.score = match;
					} else {
						// re-run the scorer on the label in the hope of a result BUT use the rank
						// of the filterText-match
						item.score = anyScore(word, wordLow, wordPos, textLabel, item.labelLow, 0);
						item.score[0] = match[0]; // use score from filterText
					}

				} else {
					// by default match `word` against the `label`
					let match = scoreFn(word, wordLow, wordPos, textLabel, item.labelLow, 0, false);
					if (!match) {
						continue; // NO match
					}
					item.score = match;
				}
			}

			item.idx = i;
			item.distance = this._wordDistance.distance(item.position, item.completion);
			target.push(item as StrictCompletionItem);

			// update stats
			labelLengths.push(textLabel.length);
		}

		this._filteredItems = target.sort(this._snippetCompareFn);
		this._refilterKind = Refilter.Nothing;
		this._stats = {
			pLabelLen: labelLengths.length ?
				quickSelect(labelLengths.length - .85, labelLengths, (a, b) => a - b)
				: 0
		};
	}

	private static _compareCompletionItems(a: StrictCompletionItem, b: StrictCompletionItem): number {
		if (a.score[0] > b.score[0]) {
			return -1;
		} else if (a.score[0] < b.score[0]) {
			return 1;
		} else if (a.distance < b.distance) {
			return -1;
		} else if (a.distance > b.distance) {
			return 1;
		} else if (a.idx < b.idx) {
			return -1;
		} else if (a.idx > b.idx) {
			return 1;
		} else {
			return 0;
		}
	}

	private static _compareCompletionItemsSnippetsDown(a: StrictCompletionItem, b: StrictCompletionItem): number {
		if (a.completion.kind !== b.completion.kind) {
			if (a.completion.kind === CompletionItemKind.Snippet) {
				return 1;
			} else if (b.completion.kind === CompletionItemKind.Snippet) {
				return -1;
			}
		}
		return CompletionModel._compareCompletionItems(a, b);
	}

	private static _compareCompletionItemsSnippetsUp(a: StrictCompletionItem, b: StrictCompletionItem): number {
		if (a.completion.kind !== b.completion.kind) {
			if (a.completion.kind === CompletionItemKind.Snippet) {
				return -1;
			} else if (b.completion.kind === CompletionItemKind.Snippet) {
				return 1;
			}
		}
		return CompletionModel._compareCompletionItems(a, b);
	}
}
		};

		configureFont();

		data.disposables.add(this._editor.onDidChangeConfiguration(e => {
			if (e.hasChanged(EditorOption.fontInfo) || e.hasChanged(EditorOption.suggestFontSize) || e.hasChanged(EditorOption.suggestLineHeight)) {
				configureFont();
			}
		}));

		return data;
	}

	renderElement(element: CompletionItem, index: number, data: ISuggestionTemplateData): void {
		const { completion } = element;
		const textLabel = typeof completion.label === 'string' ? completion.label : completion.label.name;

		data.root.id = getAriaId(index);
		data.colorspan.style.backgroundColor = '';

		const labelOptions: IIconLabelValueOptions = {
			labelEscapeNewLines: true,
			matches: createMatches(element.score)
		};

		let color: string[] = [];
		if (completion.kind === CompletionItemKind.Color && _completionItemColor.extract(element, color)) {
			// special logic for 'color' completion items
			data.icon.className = 'icon customcolor';
			data.iconContainer.className = 'icon hide';
			data.colorspan.style.backgroundColor = color[0];

		} else if (completion.kind === CompletionItemKind.File && this._themeService.getFileIconTheme().hasFileIcons) {
			// special logic for 'file' completion items
			data.icon.className = 'icon hide';
			data.iconContainer.className = 'icon hide';
			const labelClasses = getIconClasses(this._modelService, this._modeService, URI.from({ scheme: 'fake', path: textLabel }), FileKind.FILE);
			const detailClasses = getIconClasses(this._modelService, this._modeService, URI.from({ scheme: 'fake', path: completion.detail }), FileKind.FILE);
			labelOptions.extraClasses = labelClasses.length > detailClasses.length ? labelClasses : detailClasses;

		} else if (completion.kind === CompletionItemKind.Folder && this._themeService.getFileIconTheme().hasFolderIcons) {
			// special logic for 'folder' completion items
			data.icon.className = 'icon hide';
			data.iconContainer.className = 'icon hide';
			labelOptions.extraClasses = flatten([
				getIconClasses(this._modelService, this._modeService, URI.from({ scheme: 'fake', path: textLabel }), FileKind.FOLDER),
				getIconClasses(this._modelService, this._modeService, URI.from({ scheme: 'fake', path: completion.detail }), FileKind.FOLDER)
			]);
		} else {
			// normal icon
			data.icon.className = 'icon hide';
			data.iconContainer.className = '';
			data.iconContainer.classList.add('suggest-icon', ...completionKindToCssClass(completion.kind).split(' '));
		}

		if (completion.tags && completion.tags.indexOf(CompletionItemTag.Deprecated) >= 0) {
			labelOptions.extraClasses = (labelOptions.extraClasses || []).concat(['deprecated']);
			labelOptions.matches = [];
		}

		data.iconLabel.setLabel(textLabel, undefined, labelOptions);
		if (typeof completion.label === 'string') {
			data.parametersLabel.textContent = '';
			data.qualifierLabel.textContent = '';
			data.detailsLabel.textContent = (completion.detail || '').replace(/\n.*$/m, '');
			data.root.classList.add('string-label');
			data.root.title = '';
		} else {
			data.parametersLabel.textContent = (completion.label.parameters || '').replace(/\n.*$/m, '');
			data.qualifierLabel.textContent = (completion.label.qualifier || '').replace(/\n.*$/m, '');
			data.detailsLabel.textContent = (completion.label.type || '').replace(/\n.*$/m, '');
			data.root.classList.remove('string-label');
			data.root.title = `${textLabel}${completion.label.parameters ?? ''}  ${completion.label.qualifier ?? ''}  ${completion.label.type ?? ''}`;
		}

		if (this._editor.getOption(EditorOption.suggest).showInlineDetails) {
			show(data.detailsLabel);
		} else {
			hide(data.detailsLabel);
		}

completionModel.test.ts
suggest.test.ts
suggestController.test.ts
suggestMemory.test.ts
suggestModel.test.ts
wordDistance.test.ts

~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; cat src/tsconfig.json src/tsconfig.base.json; cat > /tmp/b.sh <<'E'\ncd /testbed/src && ../node_modules/.bin/tsc --outDir /tmp/out --rootDir . --baseUrl . --module commonjs --target es2019 --experimentalDecorators --lib ES2018,DOM,DOM.Iterable,ES5,ES2015.Promise,ScriptHost --skipLibCheck --strict --types node,mocha typings/require.d.ts typings/thenable.d.ts vs/base/test/common/filters.test.ts vs/base/test/common/filters.perf.test.ts vs/editor/contrib/suggest/test/completionModel.test.ts 2>&1 | tail -20\nE\ntime bash /tmp/b.sh; ls /tmp/out/vs\ncat > /tmp/x.js <<'E'\nconst f=require('vs/base/common/filters');\nfunction s(p,w,fn='fuzzyScore',weak=false){const r=f[fn](p,p.toLowerCase(),0,w,w.toLowerCase(),0,weak);if(!r)return 'undef';let o='',pos=0;for(const m of f.createMatches(r)){o+=w.slice(pos,m.start)+w.slice(m.start,m.end).replace(/./g,'^$&');pos=m.end}return o+w.slice(pos)+'  '+r[0]}\nfor(const [p,w] of [['di','div div'],['d','div div'],['di','div.div'],['div','div div'],['di','div>div'],['di','divdiv'],['di','div - div'],['di','<div></div>'],['di','.div.div'],['di','div, div'],['<di','<div></div>'],['di','div (div)'],['di','div id'],['di','div is a div'],['di','div.name with a long long long long long long long long div'],['co','console.co'],['di','x-div-div']]) console.log(p,'|',s(p,w),'|',s(p,w,'fuzzyScoreGracefulAggressive'),'|',s(p,w,'anyScore'));\nE\nNODE_PATH=/tmp/out node /tmp/x.js",
 "timeout_s": 600
}
~~~

**Result 5**

~~~
exit code 0, 8.9s
{
	"extends": "./tsconfig.base.json",
	"compilerOptions": {
		"removeComments": false,
		"preserveConstEnums": true,
		"sourceMap": false,
		"outDir": "../out/vs",
		"target": "es2017",
		"types": [
			"keytar",
			"mocha",
			"semver",
			"sinon",
			"winreg",
			"trusted-types"
		]
	},
	"include": [
		"./typings",
		"./vs"
	]
}
{
	"compilerOptions": {
		"module": "amd",
		"moduleResolution": "node",
		"experimentalDecorators": true,
		"noImplicitReturns": true,
		"noUnusedLocals": true,
		"allowUnreachableCode": false,
		"strict": true,
		"forceConsistentCasingInFileNames": true,
		"baseUrl": ".",
		"paths": {
			"vs/*": [
				"./vs/*"
			]
		},
		"lib": [
			"ES2015",
			"ES2016.Array.Include",
			"ES2017.String",
			"ES2018.Promise",
			"DOM",
			"DOM.Iterable",
			"WebWorker.ImportScripts"
		]
	}
}

real	0m8.449s
user	0m11.850s
sys	0m0.447s
base
editor
platform
di | ^d^iv div  16 | ^d^iv div  16 | ^d^iv div  16
d | ^div div  8 | ^div div  8 | ^div div  8
di | ^d^iv.div  16 | ^d^iv.div  16 | ^d^iv.div  16
div | ^d^i^v div  24 | ^d^i^v div  24 | ^d^i^v div  24
di | ^d^iv>div  16 | ^d^iv>div  16 | ^d^iv>div  16
di | ^d^ivdiv  16 | ^d^ivdiv  16 | ^d^ivdiv  16
di | ^d^iv - div  16 | ^d^iv - div  16 | ^d^iv - div  16
di | <div></^d^iv>  2 | <div></^d^iv>  2 | <div></^d^iv>  2
di | .^d^iv.div  8 | .^d^iv.div  8 | .^d^iv.div  8
di | ^d^iv, div  16 | ^d^iv, div  16 | ^d^iv, div  16
<di | ^<^d^iv></div>  24 | ^<^d^iv></div>  24 | ^<^d^iv></div>  24
di | ^d^iv (div)  16 | ^d^iv (div)  16 | ^d^iv (div)  16
di | ^d^iv id  16 | ^d^iv id  16 | ^d^iv id  16
di | ^d^iv is a div  16 | ^d^iv is a div  16 | ^d^iv is a div  16
di | ^d^iv.name with a long long long long long long long long div  16 | ^d^iv.name with a long long long long long long long long div  16 | ^d^iv.name with a long long long long long long long long div  16
co | ^c^onsole.co  16 | ^c^onsole.co  16 | ^c^onsole.co  16
di | x-^d^iv-div  5 | x-^d^iv-div  5 | x-^d^iv-div  5

~~~

#### 6. bash

~~~
cd /testbed; grep -n -B3 -A32 "function isWordSeparator\|wordSeparators" src/vs/base/common/filters.ts | head -90; git log --format='%h %s' -S'CharCode.DollarSign' -- src/vs/base/common/filters.ts; git log --format='%h %s' -S'CharCode.Colon' -- src/vs/base/common/filters.ts; grep -n "LessThan\|GreaterThan\|Open\|Close" src/vs/base/common/charCode.ts; sed -n 1,75p src/vs/editor/contrib/suggest/test/completionModel.test.ts; tail -50 src/vs/editor/contrib/suggest/test/completionModel.test.ts
cat >> /tmp/x.js <<'E'
console.log('---');
for(const [p,w] of [['di','(div) div'],['di','[div] div'],['di','{div} div'],['di','<b>div</b>/div'],['di','foo.bar.div.div'],['di','<div id="a"></div>'],['di','<div class="di"></div>'],['div','<div></div>'],['Di','<div></div>'],['<div','<div></div>'],['</di','<div></div>'],['di','<div>'],['di','xdiv/div'],['di','</div>'],['sp','<span></span>'],['di','<div><div></div></div>'],['di','foo(div, div)'],['di','foo:<div></div>'],['di','xdiv<div>']]) console.log(p,'|',s(p,w),'|',s(p,w,'fuzzyScoreGracefulAggressive'),'|',s(p,w,'anyScore'));
E
NODE_PATH=/tmp/out node /tmp/x.js | sed '1,/---/d'
cd /tmp/out && NODE_PATH=/tmp/out /testbed/node_modules/.bin/mocha --ui tdd vs/base/test/common/filters.test.js 2>&1 | tail -15; NODE_PATH=/tmp/out /testbed/node_modules/.bin/mocha --ui tdd vs/editor/contrib/suggest/test/completionModel.test.js 2>&1 | tail -30
~~~

**Result 6**

~~~
exit code 0, 3.8s
119-	);
120-}
121-
122:const wordSeparators = new Set<number>();
123-'`~!@#$%^&*()-=+[{]}\\|;:\'",.<>/?'
124-	.split('')
125:	.forEach(s => wordSeparators.add(s.charCodeAt(0)));
126-
127:function isWordSeparator(code: number): boolean {
128:	return isWhitespace(code) || wordSeparators.has(code);
129-}
130-
131-function charactersMatch(codeA: number, codeB: number): boolean {
132-	return (codeA === codeB) || (isWordSeparator(codeA) && isWordSeparator(codeB));
133-}
134-
135-function isAlphanumeric(code: number): boolean {
136-	return isLower(code) || isUpper(code) || isNumber(code);
137-}
138-
139-function join(head: IMatch, tail: IMatch[]): IMatch[] {
140-	if (tail.length === 0) {
141-		tail = [head];
142-	} else if (head.end === tail[0].start) {
143-		tail[0].start = head.start;
144-	} else {
145-		tail.unshift(head);
146-	}
147-	return tail;
148-}
149-
150-function nextAnchor(camelCaseWord: string, start: number): number {
151-	for (let i = start; i < camelCaseWord.length; i++) {
152-		const c = camelCaseWord.charCodeAt(i);
153-		if (isUpper(c) || isNumber(c) || (i > 0 && !isAlphanumeric(camelCaseWord.charCodeAt(i - 1)))) {
154-			return i;
155-		}
156-	}
157-	return camelCaseWord.length;
158-}
159-
160-function _matchesCamelCase(word: string, camelCaseWord: string, i: number, j: number): IMatch[] | null {
9969ff283f filter - make dollar sign a strong character
62194ce624 some more perf tweaks for #15419
62:	OpenParen = 40,
66:	CloseParen = 41,
114:	LessThan = 60,
122:	GreaterThan = 62,
162:	OpenSquareBracket = 91,
170:	CloseSquareBracket = 93,
214:	OpenCurlyBrace = 123,
222:	CloseCurlyBrace = 125,
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { IPosition } from 'vs/editor/common/core/position';
import * as modes from 'vs/editor/common/modes';
import { CompletionModel } from 'vs/editor/contrib/suggest/completionModel';
import { CompletionItem, getSuggestionComparator, SnippetSortOrder } from 'vs/editor/contrib/suggest/suggest';
import { WordDistance } from 'vs/editor/contrib/suggest/wordDistance';
import { EditorOptions, InternalSuggestOptions } from 'vs/editor/common/config/editorOptions';

export function createSuggestItem(label: string, overwriteBefore: number, kind = modes.CompletionItemKind.Property, incomplete: boolean = false, position: IPosition = { lineNumber: 1, column: 1 }, sortText?: string, filterText?: string): CompletionItem {
	const suggestion: modes.CompletionItem = {
		label,
		sortText,
		filterText,
		range: { startLineNumber: position.lineNumber, startColumn: position.column - overwriteBefore, endLineNumber: position.lineNumber, endColumn: position.column },
		insertText: label,
		kind
	};
	const container: modes.CompletionList = {
		incomplete,
		suggestions: [suggestion]
	};
	const provider: modes.CompletionItemProvider = {
		provideCompletionItems(): any {
			return;
		}
	};

	return new CompletionItem(position, suggestion, container, provider);
}
suite('CompletionModel', function () {

	let defaultOptions = <InternalSuggestOptions>{
		insertMode: 'insert',
		snippetsPreventQuickSuggestions: true,
		filterGraceful: true,
		localityBonus: false,
		shareSuggestSelections: false,
		showIcons: true,
		showMethods: true,
		showFunctions: true,
		showConstructors: true,
		showFields: true,
		showVariables: true,
		showClasses: true,
		showStructs: true,
		showInterfaces: true,
		showModules: true,
		showProperties: true,
		showEvents: true,
		showOperators: true,
		showUnits: true,
		showValues: true,
		showConstants: true,
		showEnums: true,
		showEnumMembers: true,
		showKeywords: true,
		showWords: true,
		showColors: true,
		showFiles: true,
		showReferences: true,
		showFolders: true,
		showTypeParameters: true,
		showSnippets: true,
	};

	let model: CompletionModel;

	setup(function () {

		model = new CompletionModel([
			createSuggestItem('foo', 3),
		model.lineContext = { leadingLineContent: 'cn', characterCountDelta: 2 };
		assert.equal(model.items.length, 2);

		// query gets shorter, refilter everything
		model.lineContext = { leadingLineContent: '', characterCountDelta: 0 };
		assert.equal(model.items.length, 5);
	});

	test('Have more relaxed suggest matching algorithm #15419', function () {
		model = new CompletionModel([
			createSuggestItem('result', 0),
			createSuggestItem('replyToUser', 0),
			createSuggestItem('randomLolut', 0),
			createSuggestItem('car', 0),
			createSuggestItem('foo', 0),
		], 1, {
			leadingLineContent: '',
			characterCountDelta: 0
		}, WordDistance.None, EditorOptions.suggest.defaultValue, EditorOptions.snippetSuggestions.defaultValue, undefined);

		// query gets longer, narrow down the narrow-down'ed-set from before
		model.lineContext = { leadingLineContent: 'rlut', characterCountDelta: 4 };
		assert.equal(model.items.length, 3);

		const [first, second, third] = model.items;
		assert.equal(first.completion.label, 'result'); // best with `rult`
		assert.equal(second.completion.label, 'replyToUser');  // best with `rltu`
		assert.equal(third.completion.label, 'randomLolut');  // best with `rlut`
	});

	test('Emmet suggestion not appearing at the top of the list in jsx files, #39518', function () {
		model = new CompletionModel([
			createSuggestItem('from', 0),
			createSuggestItem('form', 0),
			createSuggestItem('form:get', 0),
			createSuggestItem('testForeignMeasure', 0),
			createSuggestItem('fooRoom', 0),
		], 1, {
			leadingLineContent: '',
			characterCountDelta: 0
		}, WordDistance.None, EditorOptions.suggest.defaultValue, EditorOptions.snippetSuggestions.defaultValue, undefined);

		model.lineContext = { leadingLineContent: 'form', characterCountDelta: 4 };
		assert.equal(model.items.length, 5);
		const [first, second, third] = model.items;
		assert.equal(first.completion.label, 'form'); // best with `form`
		assert.equal(second.completion.label, 'form:get');  // best with `form`
		assert.equal(third.completion.label, 'from');  // best with `from`
	});
});
di | (div) ^d^iv  2 | (div) ^d^iv  2 | (div) ^d^iv  2
di | [div] ^d^iv  2 | [div] ^d^iv  2 | [div] ^d^iv  2
di | {div} ^d^iv  2 | {div} ^d^iv  2 | {div} ^d^iv  2
di | <b>div</b>/^d^iv  2 | <b>div</b>/^d^iv  2 | <b>div</b>/^d^iv  2
di | foo.bar.^d^iv.div  2 | foo.bar.^d^iv.div  2 | foo.bar.^d^iv.div  2
di | <div id="a"></^d^iv>  2 | <div id="a"></^d^iv>  2 | <div id="a"></^d^iv>  2
di | <div class="^d^i"></div>  2 | <div class="^d^i"></div>  2 | <div class="^d^i"></div>  2
div | <div></^d^i^v>  7 | <div></^d^i^v>  7 | <div></^d^i^v>  7
Di | <div></^d^iv>  2 | <div></^d^iv>  2 | <div></^d^iv>  2
<div | ^<^d^i^v></div>  32 | ^<^d^i^v></div>  32 | ^<^d^i^v></div>  32
</di | ^<div><^/^d^iv>  16 | ^<div><^/^d^iv>  16 | ^<div><^/^d^iv>  16
di | undef | undef | <^d^iv>  -1
di | xdiv/^d^iv  2 | xdiv/^d^iv  2 | xdiv/^d^iv  2
di | </^d^iv>  5 | </^d^iv>  5 | </^d^iv>  5
sp | <span></^s^pan>  2 | <span></^s^pan>  2 | <span></^s^pan>  2
di | <div><div></^d^iv></div>  2 | <div><div></^d^iv></div>  2 | <div><div></^d^iv></div>  2
di | foo(div, ^d^iv)  2 | foo(div, ^d^iv)  2 | foo(div, ^d^iv)  2
di | foo:<div></^d^iv>  2 | foo:<div></^d^iv>  2 | foo:<div></^d^iv>  2
di | undef | undef | x^d^iv<div>  -1
    ✓ Cannot set property '1' of undefined, #26511
    ✓ Vscode 1.12 no longer obeys 'sortText' in completion items (from language server), #26096
    ✓ patternPos isn't working correctly #79815
    ✓ topScore - fuzzyScore
    ✓ Unexpected suggestion scoring, #28791
    ✓ HTML closing tag proposal filtered out #38880
    ✓ fuzzyScoreGraceful
    ✓ List highlight filter: Not all characters from match are highlighterd #66923
    ✓ Autocompletion is matched against truncated filterText to 54 characters #74133
    ✓ "Go to Symbol" with the exact method name doesn't work as expected #84787
    ✓ Suggestion is not highlighted #85826


  33 passing (62ms)

    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/out/vs/platform/actions/common/actions.js:17:19)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/out/vs/editor/contrib/suggest/suggest.js:16:19)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/out/vs/editor/contrib/suggest/test/completionModel.test.js:10:19)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:20:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:33:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:431:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/lib/command.js:241:49

~~~

**Solver note**

~~~
The `di` bug reproduces on `<div></div>` because `/` is treated as a separator but `<` isn't, so the second `div` scores as a strong match. I'm writing the tests first.


~~~

#### 7. edit

~~~
{
 "path": "src/vs/base/test/common/filters.test.ts",
 "old": "\t\tassertMatches('SemanticTokens', 'SemanticTokensEdits', '^S^e^m^a^n^t^i^c^T^o^k^e^n^sEdits', fuzzyScoreGracefulAggressive);\n\t});\n",
 "new": "\t\tassertMatches('SemanticTokens', 'SemanticTokensEdits', '^S^e^m^a^n^t^i^c^T^o^k^e^n^sEdits', fuzzyScoreGracefulAggressive);\n\t});\n\n\ttest('Wrong highlight if there are duplicate strings in completion item', function () {\n\t\tfor (const filter of [fuzzyScore, fuzzyScoreGraceful, fuzzyScoreGracefulAggressive, anyScore]) {\n\t\t\tassertMatches('d', '<div></div>', '<^div></div>', filter);\n\t\t\tassertMatches('di', '<div></div>', '<^d^iv></div>', filter);\n\t\t\tassertMatches('div', '<div></div>', '<^d^i^v></div>', filter);\n\t\t\tassertMatches('di', '<div id=\"a\"></div>', '<^d^iv id=\"a\"></div>', filter);\n\t\t\tassertMatches('di', '<div><div></div></div>', '<^d^iv><div></div></div>', filter);\n\n\t\t\t// other brackets\n\t\t\tassertMatches('di', '(div) div', '(^d^iv) div', filter);\n\t\t\tassertMatches('di', '[div] div', '[^d^iv] div', filter);\n\t\t\tassertMatches('di', '{div} div', '{^d^iv} div', filter);\n\t\t\tassertMatches('di', '<b>div</b>/div', '<b>^d^iv</b>/div', filter);\n\n\t\t\t// unchanged\n\t\t\tassertMatches('di', 'div div', '^d^iv div', filter);\n\t\t\tassertMatches('di', '.div.div', '.^d^iv.div', filter);\n\t\t\tassertMatches('<di', '<div></div>', '^<^d^iv></div>', filter);\n\t\t\tassertMatches('</di', '<div></div>', '^<div><^/^d^iv>', filter);\n\t\t\tassertMatches('di', 'xdiv/div', 'xdiv/^d^iv', filter);\n\t\t}\n\t\tassertMatches('iv', '<div></div>', undefined, fuzzyScore);\n\t});\n"
}
~~~

**Result 7**

~~~
Edited src/vs/base/test/common/filters.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; sed -n 1,12p src/vs/base/test/common/filters.test.ts
~~~

**Result 8**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { IFilter, or, matchesPrefix, matchesStrictPrefix, matchesCamelCase, matchesSubString, matchesContiguousSubString, matchesWords, fuzzyScore, IMatch, fuzzyScoreGraceful, fuzzyScoreGracefulAggressive, FuzzyScorer, createMatches } from 'vs/base/common/filters';

function filterOk(filter: IFilter, word: string, wordToMatchAgainst: string, highlights?: { start: number; end: number; }[]) {
	let r = filter(word, wordToMatchAgainst);
	assert(r, `${word} didn't match ${wordToMatchAgainst}`);
	if (highlights) {
		assert.deepEqual(r, highlights);

~~~

#### 9. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/test/completionModel.test.ts",
 "old": "\t\tassert.equal(third.completion.label, 'from');  // best with `from`\n\t});\n",
 "new": "\t\tassert.equal(third.completion.label, 'from');  // best with `from`\n\t});\n\n\ttest('Wrong highlight if there are duplicate strings in completion item', function () {\n\t\tmodel = new CompletionModel([\n\t\t\tcreateSuggestItem('<div></div>', 0),\n\t\t\tcreateSuggestItem('<div></div>', 0, undefined, undefined, undefined, undefined, 'div'),\n\t\t], 1, {\n\t\t\tleadingLineContent: 'di',\n\t\t\tcharacterCountDelta: 2\n\t\t}, WordDistance.None, EditorOptions.suggest.defaultValue, EditorOptions.snippetSuggestions.defaultValue, undefined);\n\n\t\tassert.equal(model.items.length, 2);\n\t\tfor (const item of model.items) {\n\t\t\tassert.deepEqual(createMatches(item.score), [{ start: 1, end: 3 }]);\n\t\t}\n\t});\n"
}
~~~

**Result 9**

~~~
Edited src/vs/editor/contrib/suggest/test/completionModel.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/test/completionModel.test.ts",
 "old": "import { IPosition } from",
 "new": "import { createMatches } from 'vs/base/common/filters';\nimport { IPosition } from"
}
~~~

**Result 10**

~~~
Edited src/vs/editor/contrib/suggest/test/completionModel.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "src/vs/base/test/common/filters.test.ts",
 "old": "fuzzyScoreGracefulAggressive, FuzzyScorer, createMatches }",
 "new": "fuzzyScoreGracefulAggressive, FuzzyScorer, createMatches, anyScore }"
}
~~~

**Result 11**

~~~
Edited src/vs/base/test/common/filters.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "src/vs/base/test/common/filters.test.ts",
 "old": "'<b>^d^iv</b>/div', filter);\n",
 "new": "'<b>^d^iv</b>/div', filter);\n\t\t\tassertMatches('di', '(a)div/div', '(a)^d^iv/div', filter);\n\t\t\tassertMatches('di', '[a]div/div', '[a]^d^iv/div', filter);\n\t\t\tassertMatches('di', '{a}div/div', '{a}^d^iv/div', filter);\n"
}
~~~

**Result 12**

~~~
Edited src/vs/base/test/common/filters.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "mkdir -p /tmp/repo && cd /tmp/repo && ln -sfn /testbed/node_modules node_modules && ln -sfn /testbed/src src && cp -r /testbed/test . && cp /testbed/package.json /testbed/product.json .\ncat > /tmp/r.sh <<'E'\ncd /testbed/src && ../node_modules/.bin/tsc -p tsconfig.json --outDir /tmp/repo/out 2>&1 | tail -20\ncp /testbed/src/vs/loader.js /tmp/repo/out/vs/ ; cd /tmp/repo\nfor t in base/test/common/filters base/test/common/fuzzyScorer base/test/browser/ui/tree/objectTree editor/contrib/suggest/test/completionModel editor/contrib/suggest/test/suggestModel editor/contrib/suggest/test/suggestController editor/contrib/suggest/test/suggestMemory; do echo \"== $t\"; node_modules/.bin/mocha test/unit/node/all.js --delay --ui tdd --run src/vs/$t.test.ts 2>&1 | grep -A25 -E \"passing|failing|Error\" | head -50; done\nE\ntime bash /tmp/r.sh",
 "timeout_s": 1200
}
~~~

**Result 13**

~~~
exit code 0, 84.4s
/bin/cp: cannot create regular file '/tmp/repo/out/vs/': Not a directory
== base/test/common/filters
Error: Cannot find module '../../../out/vs/loader'
Require stack:
- /tmp/repo/test/unit/node/all.js
- /testbed/node_modules/mocha/lib/esm-utils.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/bin/mocha
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:815:15)
    at Function.Module._load (internal/modules/cjs/loader.js:667:27)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/repo/test/unit/node/all.js:34:16)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:20:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:33:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:431:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/lib/command.js:241:49
== base/test/common/fuzzyScorer
Error: Cannot find module '../../../out/vs/loader'
Require stack:
- /tmp/repo/test/unit/node/all.js
- /testbed/node_modules/mocha/lib/esm-utils.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/bin/mocha
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:815:15)
    at Function.Module._load (internal/modules/cjs/loader.js:667:27)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/repo/test/unit/node/all.js:34:16)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:20:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:33:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:431:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/lib/command.js:241:49
== base/test/browser/ui/tree/objectTree
Error: Cannot find module '../../../out/vs/loader'
Require stack:
- /tmp/repo/test/unit/node/all.js
- /testbed/node_modules/mocha/lib/esm-utils.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/bin/mocha
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:815:15)
    at Function.Module._load (internal/modules/cjs/loader.js:667:27)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/repo/test/unit/node/all.js:34:16)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:20:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:33:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:431:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/lib/command.js:241:49
== editor/contrib/suggest/test/completionModel
Error: Cannot find module '../../../out/vs/loader'
Require stack:
- /tmp/repo/test/unit/node/all.js
- /testbed/node_modules/mocha/lib/esm-utils.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/bin/mocha
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:815:15)
    at Function.Module._load (internal/modules/cjs/loader.js:667:27)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/repo/test/unit/node/all.js:34:16)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:20:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:33:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:431:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/lib/command.js:241:49
== editor/contrib/suggest/test/suggestModel
Error: Cannot find module '../../../out/vs/loader'
Require stack:
- /tmp/repo/test/unit/node/all.js
- /testbed/node_modules/mocha/lib/esm-utils.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/bin/mocha
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:815:15)
    at Function.Module._load (internal/modules/cjs/loader.js:667:27)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/repo/test/unit/node/all.js:34:16)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:20:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:33:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:431:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/lib/command.js:241:49
== editor/contrib/suggest/test/suggestController
Error: Cannot find module '../../../out/vs/loader'
Require stack:
- /tmp/repo/test/unit/node/all.js
- /testbed/node_modules/mocha/lib/esm-utils.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/bin/mocha
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:815:15)
    at Function.Module._load (internal/modules/cjs/loader.js:667:27)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/repo/test/unit/node/all.js:34:16)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:20:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:33:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:431:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/lib/command.js:241:49
== editor/contrib/suggest/test/suggestMemory
Error: Cannot find module '../../../out/vs/loader'
Require stack:
- /tmp/repo/test/unit/node/all.js
- /testbed/node_modules/mocha/lib/esm-utils.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/bin/mocha
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:815:15)
    at Function.Module._load (internal/modules/cjs/loader.js:667:27)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/tmp/repo/test/unit/node/all.js:34:16)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:20:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:33:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:431:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/lib/command.js:241:49

real	1m22.126s
user	1m43.645s
sys	0m4.465s

~~~

#### 14. bash

~~~
ls /tmp/repo/out; ls /tmp/repo/out/* | head -20; cd /testbed; git status --short; grep -n "declare\|out/" build/lib/compilation.js | head
~~~

**Result 14**

~~~
exit code 0, 0.4s
base
code
editor
nls.mock.js
platform
workbench
/tmp/repo/out/nls.mock.js

/tmp/repo/out/base:
browser
common
node
parts
test
worker

/tmp/repo/out/code:
browser
electron-browser
electron-main
electron-sandbox
node

/tmp/repo/out/editor:
browser
common
 M package.json
 M src/vs/base/test/common/filters.test.ts
 M src/vs/editor/contrib/suggest/test/completionModel.test.ts
 M yarn.lock

~~~

**Assistant**

~~~
The type-check passes, but the output root is one level off, so I'll point it at `out/vs` and run the tests before making the fix.
~~~

#### 15. bash

~~~
{
 "command": "sed -i 's#--outDir /tmp/repo/out#--outDir /tmp/repo/out/vs#; s#head -50#head -30#; s#-p tsconfig.json#-p tsconfig.json --rootDir vs#' /tmp/r.sh\nsed -i 's#cp /testbed/src/vs/loader.js.*#(cd /testbed/src; find vs -name \"*.js\" | cpio -pdm --quiet /tmp/repo/out 2>/dev/null || find vs -name \"*.js\" -exec cp --parents {} /tmp/repo/out \\\\; ); cd /tmp/repo#' /tmp/r.sh; rm -rf /tmp/repo/out; sed -i 's/--rootDir vs//' /tmp/r.sh; cat /tmp/r.sh; bash /tmp/r.sh",
 "timeout_s": 1200
}
~~~

**Result 15**

~~~
exit code 0, 81.5s
cd /testbed/src && ../node_modules/.bin/tsc -p tsconfig.json  --outDir /tmp/repo/out/vs 2>&1 | tail -20
(cd /testbed/src; find vs -name "*.js" | cpio -pdm --quiet /tmp/repo/out 2>/dev/null || find vs -name "*.js" -exec cp --parents {} /tmp/repo/out \; ); cd /tmp/repo
for t in base/test/common/filters base/test/common/fuzzyScorer base/test/browser/ui/tree/objectTree editor/contrib/suggest/test/completionModel editor/contrib/suggest/test/suggestModel editor/contrib/suggest/test/suggestController editor/contrib/suggest/test/suggestMemory; do echo "== $t"; node_modules/.bin/mocha test/unit/node/all.js --delay --ui tdd --run src/vs/$t.test.ts 2>&1 | grep -A25 -E "passing|failing|Error" | head -30; done
== base/test/common/filters
  Errors
    ✓ should not have unexpected errors in tests


  34 passing (124ms)
  1 failing

  1) Filters
       Wrong highlight if there are duplicate strings in completion item:

      AssertionError [ERR_ASSERTION]: '<div></^div>' == '<^div></div>'
      + expected - actual

      -<div></^div>
      +<^div></div>

      at assertMatches (out/vs/base/test/common/filters.test.js:207:24)
      at Context.<anonymous> (out/vs/base/test/common/filters.test.js:429:17)
      at processImmediate (internal/timers.js:461:21)



== base/test/common/fuzzyScorer
  Errors
    ✓ should not have unexpected errors in tests


  58 passing (93ms)

== base/test/browser/ui/tree/objectTree
  Errors
    ✓ should not have unexpected errors in tests


  1 passing (20ms)
  7 failing

  1) ObjectTree
       traits are preserved according to string identity:
     TypeError: Cannot read property 'add' of undefined
      at new ListView (out/vs/base/browser/ui/list/listView.js:151:36)
      at new List (out/vs/base/browser/ui/list/listWidget.js:858:25)
      at new TreeNodeList (out/vs/base/browser/ui/tree/abstractTree.js:854:13)
      at new AbstractTree (out/vs/base/browser/ui/tree/abstractTree.js:921:25)
      at new ObjectTree (out/vs/base/browser/ui/tree/objectTree.js:17:13)
      at Context.<anonymous> (out/vs/base/test/browser/ui/tree/objectTree.test.js:187:26)
      at processImmediate (internal/timers.js:461:21)

  2) ObjectTree
       TreeNavigator
         "before each" hook for "should be able to navigate":
     TypeError: Cannot read property 'add' of undefined
      at new ListView (out/vs/base/browser/ui/list/listView.js:151:36)
      at new List (out/vs/base/browser/ui/list/listWidget.js:858:25)
      at new TreeNodeList (out/vs/base/browser/ui/tree/abstractTree.js:854:13)
      at new AbstractTree (out/vs/base/browser/ui/tree/abstractTree.js:921:25)
      at new ObjectTree (out/vs/base/browser/ui/tree/objectTree.js:17:13)
      at Context.<anonymous> (out/vs/base/test/browser/ui/tree/objectTree.test.js:32:24)
      at processImmediate (internal/timers.js:461:21)

== editor/contrib/suggest/test/completionModel
  Errors
    ✓ should not have unexpected errors in tests


  14 passing (17ms)
  1 failing

  1) CompletionModel
       Wrong highlight if there are duplicate strings in completion item:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  {
    end: 9,
    start: 7
  }
]

should loosely deep-equal

[
  {
    end: 3,
    start: 1
  }
]
      + expected - actual

       [
== editor/contrib/suggest/test/suggestModel
  Errors
    ✓ should not have unexpected errors in tests


  19 passing (155ms)

== editor/contrib/suggest/test/suggestController
  Errors

result.append is not a function
TypeError: result.append is not a function
    at _$ (/tmp/repo/out/vs/base/browser/dom.js:890:16)
    at Object.$ (/tmp/repo/out/vs/base/browser/dom.js:894:16)
    at new Sash (/tmp/repo/out/vs/base/browser/ui/sash/sash.js:53:53)
    at new ResizableHTMLElement (/tmp/repo/out/vs/editor/contrib/suggest/resizable.js:20:30)
    at new SuggestWidget (/tmp/repo/out/vs/editor/contrib/suggest/suggestWidget.js:81:28)
    at InstantiationService._createInstance (/tmp/repo/out/vs/platform/instantiation/common/instantiationService.js:88:20)
    at InstantiationService.createInstance (/tmp/repo/out/vs/platform/instantiation/common/instantiationService.js:59:31)
    at /tmp/repo/out/vs/editor/contrib/suggest/suggestController.js:83:59
    at IdleValue._executor (/tmp/repo/out/vs/base/common/async.js:673:35)
    at IdleValue.get value [as value] (/tmp/repo/out/vs/base/common/async.js:690:22)
    at /tmp/repo/out/vs/editor/contrib/suggest/suggestController.js:151:29
    at Emitter.fire (/tmp/repo/out/vs/base/common/event.js:479:38)
    at SuggestModel.trigger (/tmp/repo/out/vs/editor/contrib/suggest/suggestModel.js:310:32)
    at SuggestController.triggerSuggest (/tmp/repo/out/vs/editor/contrib/suggest/suggestController.js:347:28)
    at Context.<anonymous> (/tmp/repo/out/vs/editor/contrib/suggest/test/suggestController.test.js:62:24)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:364:21)
    at Test.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:352:5)
    at Runner.runTest (/testbed/node_modules/mocha/lib/runner.js:677:10)
    at /testbed/node_modules/mocha/lib/runner.js:801:12
    at next (/testbed/node_modules/mocha/lib/runner.js:594:14)
    at /testbed/node_modules/mocha/lib/runner.js:604:7
    at next (/testbed/node_modules/mocha/lib/runner.js:486:14)
    at cbHookRun (/testbed/node_modules/mocha/lib/runner.js:551:7)
    at done (/testbed/node_modules/mocha/lib/runnable.js:308:5)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:387:7)
--
== editor/contrib/suggest/test/suggestMemory
  Errors
    ✓ should not have unexpected errors in tests


  21 passing (22ms)
  1 failing

  1) CompletionModel
       Wrong highlight if there are duplicate strings in completion item:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  {
    end: 9,
    start: 7
  }
]

should loosely deep-equal

[
  {
    end: 3,
    start: 1
  }
]
      + expected - actual

       [

~~~

**Assistant**

~~~
Both new tests fail for the reason in the issue. The `objectTree` and `suggestController` failures come from the old jsdom and were there before the fix.
~~~

#### 16. edit

~~~
{
 "path": "src/vs/base/common/filters.ts",
 "old": "\t\tcase CharCode.DollarSign:\n\t\t\treturn true;",
 "new": "\t\tcase CharCode.DollarSign:\n\t\tcase CharCode.LessThan:\n\t\tcase CharCode.GreaterThan:\n\t\tcase CharCode.OpenParen:\n\t\tcase CharCode.CloseParen:\n\t\tcase CharCode.OpenSquareBracket:\n\t\tcase CharCode.CloseSquareBracket:\n\t\tcase CharCode.OpenCurlyBrace:\n\t\tcase CharCode.CloseCurlyBrace:\n\t\t\treturn true;"
}
~~~

**Result 16**

~~~
Edited src/vs/base/common/filters.ts (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "bash /tmp/r.sh 2>&1 | grep -vE \"^ +at |^$\"; cd /testbed; git status --short; git diff src/vs/base/common",
 "timeout_s": 1200
}
~~~

**Result 17**

~~~
exit code 0, 98.9s
== base/test/common/filters
  Errors
    ✓ should not have unexpected errors in tests
  35 passing (56ms)
== base/test/common/fuzzyScorer
  Errors
    ✓ should not have unexpected errors in tests
  58 passing (84ms)
== base/test/browser/ui/tree/objectTree
  Errors
    ✓ should not have unexpected errors in tests
  1 passing (18ms)
  7 failing
  1) ObjectTree
       traits are preserved according to string identity:
     TypeError: Cannot read property 'add' of undefined
  2) ObjectTree
       TreeNavigator
         "before each" hook for "should be able to navigate":
     TypeError: Cannot read property 'add' of undefined
== editor/contrib/suggest/test/completionModel
  Errors
    ✓ should not have unexpected errors in tests
  15 passing (25ms)
== editor/contrib/suggest/test/suggestModel
  Errors
    ✓ should not have unexpected errors in tests
  19 passing (198ms)
== editor/contrib/suggest/test/suggestController
  Errors
result.append is not a function
TypeError: result.append is not a function
--
== editor/contrib/suggest/test/suggestMemory
  Errors
    ✓ should not have unexpected errors in tests
  22 passing (17ms)
 M package.json
 M src/vs/base/common/filters.ts
 M src/vs/base/test/common/filters.test.ts
 M src/vs/editor/contrib/suggest/test/completionModel.test.ts
 M yarn.lock
diff --git a/src/vs/base/common/filters.ts b/src/vs/base/common/filters.ts
index adff051735..3b29c04e64 100644
--- a/src/vs/base/common/filters.ts
+++ b/src/vs/base/common/filters.ts
@@ -479,6 +479,14 @@ function isSeparatorAtPos(value: string, index: number): boolean {
        case CharCode.DoubleQuote:
        case CharCode.Colon:
        case CharCode.DollarSign:
+		case CharCode.LessThan:
+		case CharCode.GreaterThan:
+		case CharCode.OpenParen:
+		case CharCode.CloseParen:
+		case CharCode.OpenSquareBracket:
+		case CharCode.CloseSquareBracket:
+		case CharCode.OpenCurlyBrace:
+		case CharCode.CloseCurlyBrace:
            return true;
        default:
            return false;

~~~

**Assistant**

~~~
Typing `di` now highlights the first `div` in a suggestion like `<div></div>`, not the one in the closing tag. The issue only shows a GIF, which I couldn't view. I took `<div></div>` as the label because it reproduces exactly the behaviour described.

**Cause:** the fuzzy matcher prefers matches that start right after a separator. `/` counted as a separator but `<` didn't, so the `div` in `</div>` scored higher than the one in `<div>`. Labels like `(div) div`, `[div] div` and `{div} div` had the same problem.

**Fix:** in `src/vs/base/common/filters.ts`, `isSeparatorAtPos` now treats `< > ( ) [ ] { }` as separators. No types or function signatures changed.

**Side effect:** text right after a bracket now counts as a good place to start a match. For example, `di` now matches a suggestion labelled `<div>`, which was filtered out before. Everything that uses this matcher is affected, including tree filtering and go to symbol, so ranking can shift slightly for labels with brackets.

**Tests:**
- I added cases to `filters.test.ts` and `completionModel.test.ts`, covering all the scoring functions, each bracket type, labels with a separate `filterText`, and matches that should stay the same. They failed before the fix and pass now.
- The existing tests in those two files pass, as do the `fuzzyScorer`, `suggestModel` and `suggestMemory` tests, and `src` type-checks cleanly.
- The `objectTree` and `suggestController` tests can't run properly here because the Node test setup's jsdom lacks some DOM features. They failed the same way before the fix, so tree filtering and the suggest widget itself are untested.
~~~

Session completed.
