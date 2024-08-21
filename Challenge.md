## 🎯 챌린지

**챌린지** 기능은 사용자가 다양한 건강 및 운동 목표를 설정하고, 이를 통해 자신을 도전할 수 있는 기능을 제공합니다. <br/>
챌린지를 생성하고 관리하며, 목표에 맞는 챌린지를 쉽게 찾고 참여할 수 있습니다.

### ⚙ 기능

1. **챌린지 목록 조회**
   - 현재 진행 중이거나 완료된 챌린지 목록을 조회할 수 있습니다.<br/> 각 챌린지의 상태와 참여 여부를 확인할 수 있습니다.

2. **챌린지 생성 및 수정, 삭제**
   - 사용자는 새로운 챌린지를 생성하고, 필요에 따라 해당 챌린지를 수정하거나 삭제할 수 있습니다.

3. **챌린지 필터링 기능**
   - 사용자는 특정 조건에 맞는 챌린지를 쉽게 찾을 수 있도록 필터링 기능을 사용할 수 있습니다.

4. **챌린지 인증**
   - 매일 챌린지 진행 상황을 인증하고, 다른 사람들과 함께 도전하면서 목표 달성을 위한 동기부여를 받을 수 있습니다.

### 💻 Code

<details>
<summary>챌린지 목록 조회</summary>

```typescript
// 인기있는 챌린지를 가져옵니다.
const { data: challenges, isPending } = useGetPopularChallenges();
```

```jsx
// Swiper를 사용해서 자연스럽게 옆으로 드래그할 수 있게합니다.
// 또한 전체보기 링크를 통해 모든 챌린지를 보러가거나
// 각 챌린지를 클릭해 챌린지 페이지로 이동합니다.
<article className="flex flex-col gap-4">
    <div className="flex justify-between px-4">
        <ArticleTitle icon="🔥" title="가장 핫한 챌린지" />
        <Link className="text-sm text-primary-100" href="/challenges/all">
            전체보기 &gt;
        </Link>
    </div>

    <div className="overflow-hidden flex justify-center">
        <div className="w-[810px]">
            <Swiper
                // install Swiper modules
                ref={swiperRef}
                modules={[Navigation, Pagination, Scrollbar, A11y]}
                spaceBetween={0}
                slidesPerView={3}
                scrollbar={{ draggable: true, hide: true, enabled: false }}
            >
                {isPending
                    ? loadingSlides.map((challenge: PopularChallengesTypes, i: number) => {
                        return (
                            <SwiperSlide key={challenge.id}>
                                <SlideItem challenge={challenge} index={i - 1} activeIndex={activeIndex} />
                            </SwiperSlide>
                        );
                    })
                    : getChallengeList().map((challenge: PopularChallengesTypes, i: number) => {
                        return (
                            <SwiperSlide key={challenge.id}>
                                <SlideItem challenge={challenge} index={i - 1} activeIndex={activeIndex} />
                            </SwiperSlide>
                        );
                    })}
            </Swiper>
        </div>
    </div>
</article>
```

```typescript
// 참여중인 챌린지를 가져옵니다.
const data = await api.dashboard.getJoinedMyChallenges(supabase);
```

```jsx
// 내가 참여중인 챌린지를 한눈에 볼 수 있습니다.
// 챌린지를 클릭해 상세 페이지로 이동할 수 있습니다.
<section className="flex flex-col gap-4">
    <div className="w-full flex justify-between items-center">
        <ArticleTitle icon="🤛" title="내가 참여중인 챌린지" />
        <p className="text-white/50 text-sm">총 {challenges?.length}개</p>
    </div>
    <ul className="flex flex-col gap-2">
        {_.isEmpty(challenges) ? (
            <p className="w-full flex justify-center py-4 text-white/70">아직 신청한 챌린지가 없습니다.</p>
        ) : (
            challenges?.map((challenge) => {
                return (
                    <li key={challenge.id}>
                        {challenge.challenges && (
                            <Link href={`/challenges/${challenge.challenges.id}/detail`}>
                                <ChallengeItem challenge={challenge.challenges} />
                            </Link>
                        )}
                    </li>
                );
            })
        )}
    </ul>
</section>
```

</details>

<details>
<summary>챌린지 생성</summary>

```typescript
// 챌린지 생성에 필요한 함수들을 가져옵니다.
// 각각 이미지업로드, 챌린지 생성, 챌린지 신청에 필요합니다.
const { mutate: upload, isPending: uploading } = useImageUpload();
const { mutate: challengeRegister, isPending } = useChallengeRegister();
const { mutate: joinChallenge } = useChallengeJoin();
```

```typescript
// 먼저 간단한 유효성 검사를 해줍니다.
// 사진이 있는지 각 필드들이 입력되어있는지 확인합니다.
const handleSubmit = async (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const files = inputRef?.current?.files;

    if (isImageDel || !files || !files.length) {
        console.error('Challenge Register Image Error : 사진을 등록해 주세요.');
        setErr((prev) => ({ ...prev, image: `사진을(를) 등록해 주세요.` }));
        return;
    }

    const formData = new FormData(e.currentTarget);

    const fields: (keyof FormFields)[] = ['title', 'content', 'startDate', 'endDate', 'category'];
    const formFields: Partial<FormFields> = {};

    for (const field of fields) {
        const value = formData.get(field);
        if (typeof value !== 'string' || value.trim() === '') {
            console.error(`Challenge Register ${field} Error : ${formattingChallengeError(field)}`);
            setErr((prev) => ({ ...prev, [field]: `${formattingChallengeError(field)}` }));
            return;
        }
        formFields[field] = value.trim();
    }

    const { title, content, startDate, endDate, category } = formFields as FormFields;

    const form = new FormData();
    Array.from(files).forEach((filee, i) => {
        form.append(`file[${i}]`, filee);
    });
```

```typescript
// 먼저 이미지를 업로드합니다.
// 버튼을 눌러야만 업로드 하기 때문에 불필요한 이미지는 업로드하지 않습니다.
const response = await modal.confirm(['등록하시겠습니까?']);
if (response) {
    upload(
        { storage: 'challengeRegister', form },
        {
            // 업로드에 성공했다면 챌린지를 생성합니다.
            onSuccess: async (response) => {
                const today = new Date(new Date().getTime() + 1000 * 60 * 60 * 9).toISOString().slice(0, 10);
                const registerData: Omit<Tables<'challenges'>, 'id'> = {
                    title,
                    content,
                    startDate,
                    endDate,
                    isProgress: today == startDate ? 'RUN' : 'LF',
                    createdBy: user?.id!,
                    imageURL: response.imageURLs[0],
                    tags: null,
                    rating: 0,
                    category,
                    participants: 0,
                    verifications: 0,
                };
                challengeRegister(registerData, {
                    onSuccess: (response) => {
                        const cid = response.data[0].id;
                        // 챌린지 생성에 성공했다면 생성한 챌린지의 Id를 받아와서 바로 신청해줍니다.
                        joinChallenge(cid, {
                            onSuccess: () => {
                                modal.alert(['등록 및 신청되었습니다.']);
                            },
                            onError: (error) => {
                                console.error(error);
                                modal.alert(['등록하였으나 신청에 실패하였습니다.']);
                            },
                            onSettled: () => {
                                router.replace(`/challenges/${cid}/detail`);
                            },
                        });
                    },
                    onError: (error) => {
                        modal.alert(['등록에 실패하였습니다.']);
                        console.error('Challenge Register Failed', error);
                    },
                });
            },
            onError: (error) => {
                modal.alert(['파일 형식이나 크기를 확인해주세요.']);
                console.error('UPLOAD FAILED', error);
            },
        },
    );
}
```

```jsx
// Input들은 공용 컴포넌트를 사용해서 그려줍니다.
<form onSubmit={(e) => handleSubmit(e)} className="flex flex-col gap-y-4 w-full px-4 select-none">
    {(uploading || isPending) && <Loading />}

    <div className="flex flex-col gap-y-4  ">
        <CallengeCategory />

        <ChallengeInput
            label="챌린지 이름"
            name="title"
            placeholder="최대 12글자로 작성해 주세요."
            error={err['title']}
            errorHandler={setErr}
        />

        <ChallengeInput
            maxLength={200}
            rows={6}
            label="챌린지 내용 & 인증 방법"
            name="content"
            placeholder="챌린지 내용과 인증 방법을 작성해 주세요."
            error={err['content']}
            errorHandler={setErr}
        />

        <FormCalendar />

        <div className="grid gap-y-4">
            <FormImageUploader ref={inputRef} error={err['image']} errorHandler={setErr} setIsImageDel={setIsImageDel} />
            <div className="text-white/50 flex gap-x-1">
                <AiOutlineExclamationCircle />
                <p className="text-xs"> 홍보를 위한 썸네일 이미지를 함께 업로드 해주세요!</p>
            </div>
        </div>
    </div>

    <Button type="submit" className="select-none">
        챌린지 등록하기
    </Button>
</form>
```

</details>

<details>
<summary>챌린지 수정, 삭제</summary>

```typescript
// 챌린지 수정은 작성한 사람만 해야하므로 나의 id와 챌린지 작성자 id를 비교합니다
// 비교 후 다르다면 챌린지 목록으로 리다이렉트 시킵니다.
const ChallengeUpdatePage = async ({ params }: ChallengeUpdatePageProp) => {
    const { id: cid } = params;
    const supabase = createClient();

    const {
        data: { user: me },
    } = await supabase.auth.getUser();

    const { data: challenge } = await supabase
        .from('challenges')
        .select('*')
        .match({ createdBy: me?.id, id: cid })
        .single < Tables < 'challenges' >> ();

    if (!me || challenge?.createdBy !== me?.id) {
        return redirect(`/challenges`);
    }

    return (
        <div className="size-full">
            <ChallengeUpdate challenge={challenge} />
        </div>
    );
};
```

```typescript
// 수정할 때 필요한 함수들을 가져옵니다.
const { mutate: imageUpload, isPending: uploading } = useImageUpload();
const { mutate: challengeUpdate, isPending: updating } = useChallengeUpdate();
```

```typescript
// 먼저 간단한 유효성 검사를 해줍니다.
const handleSubmit = async (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const files = inputRef?.current?.files;

    if (isImageDel || (!challenge.imageURL.length && !files?.length)) {
        console.error('Challenge Register Image Error : 사진을 올려주세요.');
        setErr((prev) => ({ ...prev, image: `사진을(를) 등록해 주세요.` }));
        return;
    }

    const formData = new FormData(e.currentTarget);
    const fields: (keyof FormFields)[] = ['title', 'content', 'startDate', 'endDate', 'category'];
    const formFields: Partial<FormFields> = {};

    for (const field of fields) {
        const value = formData.get(field);
        if (typeof value !== 'string' || value.trim() === '') {
            console.error(`Challenge Register ${field} Error : ${formattingChallengeError(field)}`);
            setErr((prev) => ({ ...prev, [field]: `${formattingChallengeError(field)}` }));
            return;
        }
        formFields[field] = value.trim();
    }

    const { title, content, startDate, endDate, category } = formFields as FormFields;
```

```typescript
// 파일을 새로 업로드 했다면 다시 파일을 업로드 해줍니다.
const response = await modal.confirm(['수정하시겠습니까?']);
if (response) {
    if (files) {
        const form = new FormData();
        Array.from(files).forEach((filee, i) => {
            form.append(`file[${i}]`, filee);
        });

        imageUpload(
            { storage: 'challengeRegister', form },
            {
                // 파일 업로드에 성공시 url을 가져와 수정에 필요한 데이터를 만듭니다.
                onSuccess: (response) => {
                    const updateData: Omit<Tables<'challenges'>, 'id'> = {
                        title,
                        content,
                        startDate,
                        endDate,
                        isProgress: challenge.isProgress,
                        createdBy: challenge.createdBy,
                        imageURL: response.imageURLs[0],
                        tags: null,
                        rating: 0,
                        category,
                        participants: challenge.participants,
                        verifications: challenge.verifications,
                    };
                    challengeUpdate(
                        { updateData, cid: challenge.id },
                        {
                            // 챌린지 수정에 성공했다면 쿼리를 무효화 시켜 데이터를 최신화합니다.
                            onSuccess: () => {
                                modal.alert(['수정하였습니다.']);
                                queryClient.invalidateQueries({ queryKey: ['joinedChallenge'] });
                                router.replace(`/challenges`);
                            },
                        },
                    );
                },
            },
        );
    } else if (challenge.imageURL) {
        const updateData: Omit<Tables<'challenges'>, 'id'> = {
            title,
            content,
            startDate,
            endDate,
            isProgress: challenge.isProgress,
            createdBy: challenge.createdBy,
            // imageURL: '/OOSIE.png',
            imageURL: challenge.imageURL,
            tags: null,
            rating: 0,
            category,
            participants: challenge.participants,
            verifications: challenge.verifications,
        };
        challengeUpdate(
            { updateData, cid: challenge.id },
            {
                onSuccess: () => {
                    modal.alert(['수정하였습니다.']);
                    queryClient.invalidateQueries({ queryKey: ['joinedChallenge'] });
                    router.replace(`/challenges`);
                },
            },
        );
    }
}
```

```jsx
// 챌린지 생성과 마찬가지로 공용 컴포넌트를 사용합니다.
<form onSubmit={(e) => handleSubmit(e)} className="flex flex-col gap-y-4 w-full ">
    {(uploading || updating) && <Loading />}
    <CallengeCategory defaultValue={challenge.category} />

    <ChallengeInput
        label="챌린지 이름"
        name="title"
        placeholder="최대 12글자로 작성해 주세요."
        error={err['title']}
        errorHandler={setErr}
        defaultValue={challenge.title}
    />

    <ChallengeInput
        maxLength={200}
        rows={6}
        label="챌린지 내용 & 인증 방법"
        name="content"
        placeholder="챌린지 내용과 인증 방법을 작성해 주세요."
        error={err['content']}
        errorHandler={setErr}
        defaultValue={challenge.content}
    />

    <FormCalendar s={new Date(challenge.startDate)} e={new Date(challenge.endDate)} />

    <div className="grid gap-y-4">
        <FormImageUploader
            ref={inputRef}
            src={[challenge.imageURL]}
            error={err['image']}
            errorHandler={setErr}
            setIsImageDel={setIsImageDel}
        />
        <div className="text-white/50 flex gap-x-1">
            <AiOutlineExclamationCircle />
            <p className="text-xs"> 홍보를 위한 썸네일 이미지를 함께 업로드 해주세요!</p>
        </div>
    </div>

    <div className="flex-1 ">
        <Button type="submit" className="select-none">
            수정하기
        </Button>
    </div>
</form>
```

```typescript
// 챌린지를 삭제하는 함수
const { mutate: challengeDelete, isPending } = useChallengeDelete();
```

```typescript
// 삭제 핸들러 함수
const handleDelete = async () => {
    setIsMenuOpen(false);
    const res = await modal.confirm(['정말 챌린지를 삭제 하시겠습니까?']);
    if (res) {
        challengeDelete(challenge.id, {
            onSuccess: () => {
                modal.alert(['삭제하였습니다.']);
                // 삭제했다면 내가 참여중인 챌린지와 챌린지 목록을 최신화 시켜줍니다.
                queryClient.invalidateQueries({ queryKey: ['joinedChallenge'] });
                queryClient.invalidateQueries({ queryKey: ['challenge', 'coming'] });
                router.replace('/challenges');
            },
        });
    }
};
```

</details>

<details>
<summary>챌린지 필터링 기능</summary>

```typescript
// 챌린지 필터링에는 zustand를 사용합니다.
const OrderTab = () => {
    const setFilter = useChallengeFilterStore((state) => state.setFilter);
    const modal = useModal();
    // 선택한 카테고리를 설정해줍니다.
    const handleClickButton = async () => {
        const filter = await modal.custom.filter();
        if (!filter) return;
        setFilter(filter);
    };

    return (
        <section className="flex justify-between">
            <Categories />
            <FilterIcon onClick={handleClickButton} />
        </section>
    );
};
```

```typescript
// 선택한 필터는 useInfiniteQuery에서 사용됩니다.
const {
    data: challenges,
    isPending,
    isFetching,
    fetchNextPage,
    hasNextPage,
} = useInfiniteQuery({
    queryKey: ['challenges', 'popular', filter],
    queryFn: ({ pageParam }) => api.challenge.getPaginationChallenges({ filter, page: pageParam, limit: LIMIT }),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => lastPage.nextPage,
});
```

```jsx
// 필터링 된 데이터를 화면에 그려줍니다.
<>
    <p className="text-white/50 text-[12px]">총 {count}개의 챌린지가 있습니다.</p>
    <div className="w-full h-full">
        <ul className="flex flex-col gap-2 overflow-scroll scroll">
            {!challenges?.pages || isPending ? (
                <SkeletonCardList length={1} />
            ) : challenges?.pages[0]?.error ? (
                <p className="w-full flex justify-center py-4 text-white/70">해당 챌린지가 없습니다.</p>
            ) : (
                challenges.pages.map((page) =>
                    page.data.map((challenge: TChallenge) => (
                        <li key={challenge.id}>
                            <Link href={`/challenges/${challenge.id}/detail`}>
                                <ChallengeItem challenge={challenge} />
                            </Link>
                        </li>
                    )),
                )
            )}
            {hasNextPage && (
                <>
                    <div className="h-12"></div>
                    <div ref={ref}></div>
                    <div className="h-18"></div>
                </>
            )}
        </ul>
    </div>
</>
```

</details>

<details>
<summary>챌린지 인증 목록</summary>

```typescript
// 인증 목록은 SSR로 동작하기 때문에 무한스크롤을 사용하기 위해 prefetchInfiniteQuery를 사용합니다.
await queryClient.prefetchInfiniteQuery({
    queryKey: ['verifications', { cid: params.id }],
    queryFn: () => fetchDataByInfinityQuery(supabase, params.id),
    getNextPageParam: (lastPage: verificationsType[], allPage: verificationsType[][]) => {
        const nextPage = lastPage.length ? allPage.length : undefined;
        return nextPage;
    },
    initialPageParam: 0,
    staleTime: Infinity,
});

// counts는 챌린지에 대한 전체 인증 갯수
// cData는 해당 챌린지의 데이터를 참여자와 함께 가져옵니다.
const counts = await fetchVerificationTotalData(supabase, params.id);
const cData = await getChallengeWithParticipants(supabase, params.id);
```

```typescript
// 현재 챌린지의 진행 여부에 따라 버튼을 조건부 렌더링합니다
const bottomButton = (
    <div className="w-full ">
        {cData?.isProgress === 'RUN' ? (
            <Link className="flex-1 " href={`/challenges/${params.id}/verification/register`}>
                <Button>인증하기</Button>
            </Link>
        ) : (
            <Button disabled>아직 시작하지 않았어요!</Button>
        )}
    </div>
);
```

```jsx
// prefetch한 데이터는 hydration 해줍니다.
return (
    <div className="relative">
      <HydrationBoundary state={dehydrate(queryClient)}>
        <VerificationList counts={counts} title={cData?.title ?? '챌린지 이름을 불러오지 못했어요..'} />
        {cData?.isParticipant && bottomButton}
      </HydrationBoundary>
    </div>
  );
```

```typescript
// 하이드레이션 된 데이터를 가져옵니다.
const {
    data: verifications,
    isFetching,
    hasNextPage,
    fetchNextPage,
} = useInfiniteQuery({
    queryKey: ['verifications', { cid: params.id }],
    queryFn: ({ pageParam }) => fetchDataByInfinityQuery(supabase, params.id as string, pageParam),
    getNextPageParam: (lastPage: verificationsType[], allPage: verificationsType[][]) => {
        const nextPage = lastPage.length === 6 ? allPage.length : undefined;
        return nextPage;
    },
    initialPageParam: 1,
    select: (data) => data.pages.flatMap((p) => p),
    staleTime: Infinity,
});
```

```typescript
// 무한스크롤을 위해 useEffect와 IntersectionObserver를 사용합니다.
const obsRef = useRef<HTMLDivElement>(null);

useEffect(() => {
    const obs = new IntersectionObserver(
        (entries, observer) => {
            if (entries[0].isIntersecting && hasNextPage) {
                fetchNextPage();
                observer.unobserve(entries[0].target);
            }
        },
        { threshold: 0.9 },
    );

    const currentRef = obsRef.current;

    if (currentRef) obs.observe(currentRef);

    return () => {
        if (currentRef) obs.unobserve(currentRef);
    };
}, [verifications, fetchNextPage, hasNextPage]);
```

```jsx
// 디자인을 위해 react-masonry-css 를 사용해서 화면에 그려줍니다.
return (
    <div className="px-4 mb-4">
        {!verifications ||
            (!verifications.length && (
                <div>
                    <LocalBanner users={0} title={title} />
                </div>
            ))}
        {verifications && verifications.length > 0 && (
            <div className="flex flex-col gap-4 px-4">
                <LocalBanner users={counts.totalUsers} title={title} />

                <ul>
                    <Masonry breakpointCols={breakPoint} className="my-masonry-grid" columnClassName="my-masonry-grid_column">
                        {verifications?.map((verification, i) => (
                            <li
                                className="list-none"
                                key={verification.id}
                                onClick={() => {
                                    openVerificationModal(verification);
                                }}
                            >
                                <VerificationItem verification={verification} />
                            </li>
                        ))}
                        {isFetching &&
                            hasNextPage &&
                            Array.from({ length: 6 }).map((_, i) => (
                                <li key={i}>
                                    <VerificationCardSkeleton />
                                </li>
                            ))}
                    </Masonry>
                </ul>
            </div>
        )}
        // 해당 부분이 화면에 보이면 데이터를 더 가져옵니다.
        {!isFetching && hasNextPage && <div ref={obsRef} className="h-20 w-full" />}
    </div>
);
```

</details>

<details>
<summary>챌린지 인증하기</summary>

```typescript
// 챌린지 데이터를 참여자와 함께 가져옵니다.
const response = await getChallengeWithParticipants(supabase, params.id);

// 신청안한사람의 접근한다면 리다이렉트 시킵니다.
if (!response || !response.isParticipant || response.isProgress !== 'RUN') {
    redirect(`/challenges/${params.id}/detail`);
}
```

```typescript
// 인증 등록 시 필요한 함수들 입니다.
const { mutate: upload, isPending: uploading } = useImageUpload();
const { mutate: verify, isPending } = useChallengeVerificationRegister();
```

```typescript
// 먼저 유효성 검사를 진행 합니다.
const handleSubmit = async (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    setErr(initialChallengeVerificationError);

    const currentTarget = e.currentTarget;
    const files = inputRef?.current?.files;

    if (!files || !files.length) {
        console.error('Challenge Verify Image Error : 사진을 올려주세요.');
        setErr((prev) => ({ ...prev, image: `사진을(를) 등록해 주세요.` }));
        return;
    }

    if (!cid) {
        console.error('Challenge Id is invalid', cid);
        return;
    }

    const formData = new FormData(currentTarget);
    const impression = formData.get('impression') as string;

    if (!impression || !impression.length) {
        console.error('Challenge Verify Impression Error : 소감을 작성해주세요.');
        setErr((prev) => ({ ...prev, impression: `소감을 작성해 주세요.` }));
        return;
    }
```

```typescript
const response = await modal.confirm(['등록하시겠습니까?']);
if (response) {
    upload(
        { storage: 'challengeVerify', form },
        {
            // 이미지 업로드에 성공했다면 데이터를 만들어서 인증을 등록합니다.
            onSuccess: async (response) => {
                const verifyData: Omit<Tables<'challengeVerify'>, 'id' | 'date'> = {
                    impression,
                    imageURLs: response.imageURLs,
                    userId: user?.id!,
                    challengeId: Number(cid),
                };

                verify(verifyData, {
                    onSuccess: () => {
                        modal.alert(['등록되었습니다.']);
                        // 인증 시 경험치를 10 올려주고 인증 데이터를 최신화 시켜줍니다.
                        levelUp({ exp: 10 });
                        queryClient.invalidateQueries({ queryKey: ['verifications', { cid: cid }] });
                        router.replace(`/challenges/${cid}/verification/list`);
                    },
                    onError: (error) => {
                        modal.alert(['등록에 실패하였습니다.']);
                        console.error('Chaalenge Verify Failed', error);
                    },
                });
            },
            onError: (error) => {
                modal.alert(['파일 형식이나 크기를 확인해주세요.']);
                console.error('UPLOAD FAILED', error);
            },
        },
    );
}
```

</details>

### 📷 View
<details>
<summary>챌린지 목록 조회</summary>

<div style={{display: flex}}>
<img src="https://github.com/user-attachments/assets/52c1aaba-59e1-46a0-963f-5602e9250ae2" />
<img src="https://github.com/user-attachments/assets/fa13ab1a-7d1f-4a3e-9bb3-02e783947a0b" />
</div>

</details>

<details>
<summary>챌린지 생성</summary>
<img src="https://github.com/user-attachments/assets/78af3021-f1ed-4374-a8c9-92fcbbb416bd" />
</details>

<details>
<summary>챌린지 수정</summary>

<div style={{display: flex}}>
<img src="https://github.com/user-attachments/assets/631c4092-1eeb-4de5-8355-bb88a02127a5" />
<img src="https://github.com/user-attachments/assets/d0190f66-6533-491a-aaad-e81ad275e3aa" />
</div>

</details>

<details>
<summary>챌린지 인증</summary>

<div style={{display: flex}}>
<img src="https://github.com/user-attachments/assets/3c7cc01c-77e3-4aff-8319-abfe3ee789cb" />
<img src="https://github.com/user-attachments/assets/eec18929-64ac-46eb-978b-929496277396" />
</div>

</details>