import React, { useMemo, useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import { ArrowRight, BarChart3, History, RotateCcw, Save } from "lucide-react";

export default function EmbeddingSimilarityRedesign() {
  const [page, setPage] = useState<"input" | "result">("input");
  const [leftDraft, setLeftDraft] = useState("");
  const [rightDraft, setRightDraft] = useState("");
  const [submittedLeft, setSubmittedLeft] = useState("");
  const [submittedRight, setSubmittedRight] = useState("");
  const [savedPairs, setSavedPairs] = useState<
    Array<{ id: number; left: string; right: string; createdAt: string }>
  >([]);

  const tokenize = (text: string) =>
    text
      .toLowerCase()
      .replace(/[^\p{L}\p{N}\s]/gu, " ")
      .split(/\s+/)
      .filter(Boolean);

  const jaccard = (a: string[], b: string[]) => {
    const A = new Set(a);
    const B = new Set(b);
    const inter = [...A].filter((x) => B.has(x)).length;
    const union = new Set([...A, ...B]).size || 1;
    return inter / union;
  };

  const containsAny = (text: string, words: string[]) => words.some((w) => text.includes(w));

  const analysis = useMemo(() => {
    const leftTokens = tokenize(submittedLeft);
    const rightTokens = tokenize(submittedRight);
    const overlap = jaccard(leftTokens, rightTokens);

    const leftRaw = submittedLeft.toLowerCase();
    const rightRaw = submittedRight.toLowerCase();

    const actionWords = ["하다", "해", "원해", "만들", "찾", "정리", "추천", "분석", "챙기", "확인"];
    const subjectWords = ["학생", "학교", "파이썬", "데이터", "우산", "비", "앱", "프로그램", "시장", "강아지"];

    const sharedAction = Number(containsAny(leftRaw, actionWords) && containsAny(rightRaw, actionWords));
    const sharedSubject = Number(containsAny(leftRaw, subjectWords) && containsAny(rightRaw, subjectWords));
    const lengthSimilarity =
      1 -
      Math.min(
        Math.abs(leftTokens.length - rightTokens.length) /
          Math.max(leftTokens.length, rightTokens.length, 1),
        1,
      );

    const semantic = Math.min(100, Math.round((overlap * 70 + sharedAction * 18 + sharedSubject * 12) * 100) / 100);
    const keyword = Math.min(100, Math.round(overlap * 10000) / 100);
    const intent = Math.min(100, Math.round((overlap * 45 + sharedAction * 35 + sharedSubject * 20) * 100) / 100);
    const structure = Math.min(100, Math.round((lengthSimilarity * 65 + overlap * 35) * 100) / 100);

    const scores = [
      {
        label: "의미 정확도",
        score: semantic,
        description: "두 문장이 전달하는 뜻이 얼마나 가까운지 분석합니다.",
      },
      {
        label: "핵심어 일치도",
        score: keyword,
        description: "중요 단어와 표현이 얼마나 겹치는지 확인합니다.",
      },
      {
        label: "의도 유사도",
        score: intent,
        description: "두 문장이 같은 목적이나 요청을 담고 있는지 봅니다.",
      },
      {
        label: "문장 구조 유사도",
        score: structure,
        description: "문장 길이와 구성 방식이 얼마나 비슷한지 비교합니다.",
      },
    ];

    const average = scores.length
      ? Math.round((scores.reduce((sum, item) => sum + item.score, 0) / scores.length) * 10) / 10
      : 0;

    let summary = "두 문장의 관련성이 낮습니다.";
    if (average >= 75) summary = "두 문장은 전반적으로 매우 유사합니다.";
    else if (average >= 55) summary = "두 문장은 꽤 비슷한 편입니다.";
    else if (average >= 35) summary = "두 문장은 일부 요소만 비슷합니다.";

    return { scores, average, summary };
  }, [submittedLeft, submittedRight]);

  const barClass = (score: number) => {
    if (score >= 75) return "bg-emerald-500";
    if (score >= 55) return "bg-sky-500";
    if (score >= 35) return "bg-amber-500";
    return "bg-rose-500";
  };

  const handleAnalyze = () => {
    if (!leftDraft.trim() || !rightDraft.trim()) return;

    setSubmittedLeft(leftDraft);
    setSubmittedRight(rightDraft);
    setSavedPairs((prev) => [
      {
        id: Date.now(),
        left: leftDraft,
        right: rightDraft,
        createdAt: new Date().toLocaleString("ko-KR"),
      },
      ...prev,
    ]);
    setPage("result");
  };

  const loadSavedPair = (left: string, right: string) => {
    setSubmittedLeft(left);
    setSubmittedRight(right);
    setLeftDraft(left);
    setRightDraft(right);
    setPage("result");
  };

  const resetAll = () => {
    setLeftDraft("");
    setRightDraft("");
    setSubmittedLeft("");
    setSubmittedRight("");
    setPage("input");
  };

  return (
    <div className="min-h-screen bg-[linear-gradient(180deg,#f8fbff_0%,#eef4ff_50%,#f8faff_100%)] text-slate-900">
      <div className="mx-auto max-w-6xl px-4 py-10 sm:px-6 lg:px-8">
        <motion.div initial={{ opacity: 0, y: 16 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.45 }}>
          <div className="rounded-[32px] border border-slate-200 bg-white p-8 shadow-[0_20px_60px_rgba(37,99,235,0.08)]">
            <div className="flex flex-col gap-6 lg:flex-row lg:items-end lg:justify-between">
              <div className="max-w-3xl">
                <Badge className="mb-4 rounded-full bg-slate-900 px-3 py-1 text-white hover:bg-slate-900">
                  Sentence Similarity Analyzer
                </Badge>
                <h1 className="text-3xl font-black tracking-tight sm:text-4xl lg:text-5xl">
                  두 문장을 저장하고
                  <br className="hidden sm:block" />
                  버튼으로 분석 화면으로 넘어가는 구조
                </h1>
                <p className="mt-4 text-base leading-7 text-slate-600 sm:text-lg">
                  예시는 없이 직접 입력한 두 문장만 저장합니다. 분석하기 버튼을 누르면 결과 페이지로 넘어가고,
                  이전에 저장한 문장 쌍도 한 페이지 안에서 다시 불러올 수 있습니다.
                </p>
              </div>
              <div className="grid grid-cols-2 gap-3 sm:grid-cols-4">
                {[
                  ["직접 입력", "예시 없음"],
                  ["한 페이지 저장", "기록 유지"],
                  ["버튼 이동", "분석 화면 전환"],
                  ["다시 불러오기", "저장 문장 활용"],
                ].map(([title, sub]) => (
                  <div key={title} className="rounded-2xl border border-slate-200 bg-slate-50 px-4 py-3 text-center">
                    <div className="text-sm font-bold text-slate-900">{title}</div>
                    <div className="text-xs text-slate-500">{sub}</div>
                  </div>
                ))}
              </div>
            </div>
          </div>
        </motion.div>

        <div className="mt-8 grid gap-6 lg:grid-cols-[1.05fr_0.95fr]">
          <AnimatePresence mode="wait">
            {page === "input" ? (
              <motion.div
                key="input-page"
                initial={{ opacity: 0, x: -16 }}
                animate={{ opacity: 1, x: 0 }}
                exit={{ opacity: 0, x: 16 }}
                transition={{ duration: 0.25 }}
                className="lg:col-span-1"
              >
                <Card className="rounded-[28px] border-slate-200 bg-white shadow-[0_12px_40px_rgba(15,23,42,0.06)]">
                  <CardHeader>
                    <CardTitle className="text-2xl">문장 입력</CardTitle>
                    <CardDescription className="text-base">
                      비교할 두 문장을 입력한 뒤 분석하기 버튼을 눌러주세요.
                    </CardDescription>
                  </CardHeader>
                  <CardContent>
                    <div className="grid gap-4 md:grid-cols-2">
                      <div className="rounded-3xl border border-slate-200 bg-slate-50 p-4">
                        <label className="mb-2 block text-sm font-bold text-slate-700">문장 A</label>
                        <Textarea
                          value={leftDraft}
                          onChange={(e) => setLeftDraft(e.target.value)}
                          placeholder="첫 번째 문장을 입력하세요"
                          className="min-h-[240px] rounded-2xl border-slate-200 bg-white p-4 text-sm leading-6"
                        />
                      </div>
                      <div className="rounded-3xl border border-slate-200 bg-slate-50 p-4">
                        <label className="mb-2 block text-sm font-bold text-slate-700">문장 B</label>
                        <Textarea
                          value={rightDraft}
                          onChange={(e) => setRightDraft(e.target.value)}
                          placeholder="두 번째 문장을 입력하세요"
                          className="min-h-[240px] rounded-2xl border-slate-200 bg-white p-4 text-sm leading-6"
                        />
                      </div>
                    </div>

                    <div className="mt-5 flex flex-wrap gap-3">
                      <Button
                        size="lg"
                        className="rounded-full px-6"
                        onClick={handleAnalyze}
                        disabled={!leftDraft.trim() || !rightDraft.trim()}
                      >
                        <BarChart3 className="mr-2 h-4 w-4" />
                        분석하기
                        <ArrowRight className="ml-2 h-4 w-4" />
                      </Button>
                      <Button variant="outline" size="lg" className="rounded-full px-6" onClick={resetAll}>
                        <RotateCcw className="mr-2 h-4 w-4" />
                        초기화
                      </Button>
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            ) : (
              <motion.div
                key="result-page"
                initial={{ opacity: 0, x: 16 }}
                animate={{ opacity: 1, x: 0 }}
                exit={{ opacity: 0, x: -16 }}
                transition={{ duration: 0.25 }}
                className="lg:col-span-1"
              >
                <Card className="rounded-[28px] border-slate-200 bg-white shadow-[0_12px_40px_rgba(15,23,42,0.06)]">
                  <CardHeader>
                    <div className="flex flex-wrap items-center justify-between gap-3">
                      <div>
                        <CardTitle className="text-2xl">분석 결과</CardTitle>
                        <CardDescription className="text-base">
                          저장된 두 문장을 4가지 항목으로 분석한 결과입니다.
                        </CardDescription>
                      </div>
                      <Button variant="outline" className="rounded-full" onClick={() => setPage("input")}>
                        입력 화면으로 돌아가기
                      </Button>
                    </div>
                  </CardHeader>
                  <CardContent>
                    <div className="grid gap-4">
                      <div className="rounded-3xl border border-slate-200 bg-slate-50 p-4">
                        <div className="mb-2 text-sm font-bold text-slate-700">문장 A</div>
                        <p className="text-sm leading-6 text-slate-600">{submittedLeft}</p>
                      </div>
                      <div className="rounded-3xl border border-slate-200 bg-slate-50 p-4">
                        <div className="mb-2 text-sm font-bold text-slate-700">문장 B</div>
                        <p className="text-sm leading-6 text-slate-600">{submittedRight}</p>
                      </div>
                    </div>

                    <div className="mt-5 rounded-[24px] border border-slate-200 bg-gradient-to-br from-sky-50 to-indigo-50 p-5">
                      <div className="text-sm font-semibold text-slate-500">종합 분석</div>
                      <div className="mt-2 flex items-end justify-between gap-4">
                        <div>
                          <div className="text-3xl font-black text-slate-900">{analysis.average}점</div>
                          <p className="mt-1 text-sm text-slate-600">{analysis.summary}</p>
                        </div>
                        <div className="w-32">
                          <div className="h-3 overflow-hidden rounded-full bg-white">
                            <div className={`h-full ${barClass(analysis.average)}`} style={{ width: `${analysis.average}%` }} />
                          </div>
                        </div>
                      </div>
                    </div>

                    <div className="mt-4 grid gap-3">
                      {analysis.scores.map((item) => (
                        <div key={item.label} className="rounded-3xl border border-slate-200 bg-slate-50 p-4">
                          <div className="flex items-start justify-between gap-4">
                            <div>
                              <h3 className="text-base font-bold text-slate-900">{item.label}</h3>
                              <p className="mt-1 text-sm leading-6 text-slate-600">{item.description}</p>
                            </div>
                            <div className="text-right">
                              <div className="text-2xl font-black text-slate-900">{item.score}</div>
                              <div className="text-xs text-slate-500">/100</div>
                            </div>
                          </div>
                          <div className="mt-3 h-2 overflow-hidden rounded-full bg-white">
                            <div className={`h-full ${barClass(item.score)}`} style={{ width: `${item.score}%` }} />
                          </div>
                        </div>
                      ))}
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            )}
          </AnimatePresence>

          <Card className="rounded-[28px] border-slate-200 bg-white shadow-[0_12px_40px_rgba(15,23,42,0.05)]">
            <CardHeader>
              <div className="flex items-center gap-2">
                <History className="h-5 w-5 text-slate-600" />
                <CardTitle className="text-xl">저장된 문장 기록</CardTitle>
              </div>
              <CardDescription>
                분석하기를 누를 때마다 현재 문장 쌍이 이 페이지 안에 저장됩니다.
              </CardDescription>
            </CardHeader>
            <CardContent>
              {savedPairs.length === 0 ? (
                <div className="rounded-3xl border border-dashed border-slate-300 bg-slate-50 p-6 text-sm leading-6 text-slate-500">
                  아직 저장된 문장 기록이 없습니다. 두 문장을 입력하고 분석하기 버튼을 눌러보세요.
                </div>
              ) : (
                <div className="grid gap-3">
                  {savedPairs.map((item, index) => (
                    <div key={item.id} className="rounded-3xl border border-slate-200 bg-slate-50 p-4">
                      <div className="mb-2 flex items-center justify-between gap-3">
                        <div className="flex items-center gap-2">
                          <Save className="h-4 w-4 text-slate-500" />
                          <span className="text-sm font-bold text-slate-800">기록 {savedPairs.length - index}</span>
                        </div>
                        <span className="text-xs text-slate-500">{item.createdAt}</span>
                      </div>
                      <div className="space-y-2 text-sm leading-6 text-slate-600">
                        <p><span className="font-semibold text-slate-800">A.</span> {item.left}</p>
                        <p><span className="font-semibold text-slate-800">B.</span> {item.right}</p>
                      </div>
                      <div className="mt-3">
                        <Button variant="outline" className="rounded-full" onClick={() => loadSavedPair(item.left, item.right)}>
                          이 문장으로 다시 분석하기
                        </Button>
                      </div>
                    </div>
                  ))}
                </div>
              )}
            </CardContent>
          </Card>
        </div>
      </div>
    </div>
  );
}
