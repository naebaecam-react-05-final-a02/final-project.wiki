## 👤 마이페이지

**마이페이지**는 사용자의 정보와 활동을 관리하는 공간입니다. <br/>
여기서 사용자는 자신의 프로필을 조회하고, 변경할 수 있으며, 자신의 활동을 한 눈에 파악할 수 있습니다.

### ⚙ 기능

1. **프로필 조회 및 변경**
   - 사용자 닉네임, 프로필 사진, 자기 소개 등의 개인 정보를 확인하고 업데이트할 수 있습니다.

2. **나의 활동 조회**
   - 내가 쓴 글, 내 활동, 좋아요 누른 글을 확인하여 사용자 본인의 활동을 추적할 수 있습니다.

3. **참여한 챌린지 확인**
   - 사용자가 참여 중인 챌린지 목록과 각 챌린지의 상태를 확인할 수 있습니다.

4. **개최한 챌린지 확인**
   - 최근의 운동 기록을 요약하여 확인할 수 있습니다.

5. **체중 변화 추이 그래프**
   - 시간에 따른 체중 변화를 시각적으로 나타낸 그래프를 통해 체중 관리의 진행 상황을 확인할 수 있습니다.

### 💻 Code

<details>
<summary>프로필 조회</summary>

```typescript
// 유저 정보를 가져옵니다.
const { data: user, isPending } = useGetUser();
```

```typescript
// 만약 유저 정보가 없이 들어왔다면 로그인 페이지로 보냅니다.
useEffect(() => {
    if (!user) {
        router.push('/log-in');
    }
}, [user]);
```

```jsx
// 가져온 유저 정보를 화면에 그려줍니다.
<article className="flex flex-col gap-6">
    <div className="flex gap-4">
        <div className="relative w-16 h-16 rounded-full border border-white overflow-hidden">
            {user?.profileURL && (
                <Image src={user?.profileURL ?? '/user/default-avatar.png'} alt={'프로필 이미지'} fill />
            )}
        </div>
        <div className=" flex-1 w-full flex flex-col justify-between">
            <div className="flex gap-2 items-center">
                <div className="text-base font-base font-medium">{user?.nickname ?? `헬린이_${user?.userIndex}`}</div>
                <p className="text-xs font-light text-primary-100">LV.1</p>
            </div>
            <p className="text-xs text-white/50 mb-[5px] font-normal">{user?.email}</p>
            <EXPBar />
            <div className="flex gap-2 text-sm"></div>
        </div>
    </div>
    <div className="my-page-intro-bg px-3 py-2 rounded-b-2xl rounded-se-2xl h-[76px] relative ">
        <div className="rounded-b-2xl rounded-se-2xl absolute inset-0 border-2 border-white/10"></div>

        {user?.introduction && user.introduction.length > 0 ? (
            <p className="text-[14px] text-white/70">{user.introduction}</p>
        ) : (
            <p className="text-[14px] text-white/70">
                안녕하세요 {user?.nickname ?? `헬린이_${user?.userIndex}`}입니다.
            </p>
        )}
    </div>
</article>
```

```typescript

```

</details>


<details>
<summary>프로필 변경</summary>

```typescript
// 프로필 수정
const { mutate: updateProfile } = useMutation({
    mutationFn: async ({ formData }: { formData: FormData }) => api.users.updateUserProfile({ formData }),
    onSuccess: async (result) => {
        if (result.status !== 200) return;
        queryClient.invalidateQueries({ queryKey: ['user'] });
        await modal.alert(['수정이 완료되었습니다']);
        router.replace('/mypage');
    },
});
```

```typescript
// 프로필 사진 변경
const handleAvatarChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    if (!e.target.files) return;
    if (_.isEmpty(e.target.files)) return;

    const file = e.target.files[0];
    setAvatarFile(file);

    const fileRead = new FileReader();
    fileRead.onload = () => {
        setAvatarPreview(fileRead.result as string);
    };

    fileRead.readAsDataURL(file);
};
```

```typescript
// 프로필 사진 삭제
const { mutate: deleteProfile } = useMutation({
    mutationFn: async () => api.users.deleteUserAvatar(),
    onSuccess: async (result) => {
        if (result.status !== 200) return;
        queryClient.invalidateQueries({ queryKey: ['user'] });
        await modal.alert(['삭제가 완료되었습니다.']);
    },
});
```

```typescript
// 닉네임 중복 확인
const validateNickname = async () => {
    if (!inputs.nickname) return modal.alert(['닉네임을 입력해주세요']);
    const { isAvailable } = await api.users.validateNickname({ nickname: inputs.nickname });
    if (!isAvailable) return await modal.alert(['이미 사용중인 닉네임입니다']);
    await modal.alert(['사용가능한 닉네임입니다']);
    return setIsNicknameValid(true);
};
```

</details>

<details>
<summary>나의 활동 조회</summary>

```typescript
// 나의 활동 데이터 가져오기
const { data: userActivities, error: userActivitiesError } = useQuery < userActivitiesTypes > ({
    queryKey: ['user', 'activities'],
    queryFn: () => api.users.getUserActivities(),
    enabled: !!user,
});
```

```jsx
// 위 데이터를 가져와 화면에 그려줍니다.
<div className="h-[112px] w-full bg-black/20 rounded-[20px] relative border-2 border-white/10">
    <div className="w-full h-full flex items-center justify-around">
        <Link
            href="/mypage/activities/my-posts"
            className="w-full flex flex-col justify-center items-center gap-4 "
        >
            <p className="text-[14px] text-white/70 ">내가 쓴 글</p>
            <p className="text-[20px] font-semibold">{userActivities?.myPosts.length}</p>
        </Link>

        <div className="bg-white/20 w-[1px] h-6"></div>
        <Link
            href="/mypage/activities/my-answers"
            className="w-full flex flex-col justify-center items-center gap-4"
        >
            <p className="text-[14px] text-white/70 ">내 활동</p>
            <p className="text-[20px] font-semibold">{userActivities?.myAnswers.length}</p>
        </Link>
        <div className="bg-white/20 w-[1px] h-6"></div>
        <Link
            href="/mypage/activities/likes-posts"
            className="w-full flex flex-col justify-center items-center gap-4"
        >
            <p className="text-[14px] text-white/70 ">좋아요 누른 글</p>
            <p className="text-[20px] font-semibold">{userActivities?.likesPosts.length}</p>
        </Link>
    </div>
</div>
```

```typescript
// 무한 스크롤을 이용해 각 활동 데이터를 그려줄 수 있게 useInfiniteQuery를 사용합니다.
// 내가 쓴 글, 내 활동, 좋아요 누른 글은 전부 같은 로직을 사용합니다.
const {
    data: likesPosts,
    isPending,
    isFetching,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
} = useInfiniteQuery({
    queryKey: ['mypage', 'activities', 'likesPosts'],
    queryFn: ({ pageParam }) => api.users.getPaginatedLikesPosts({ page: pageParam, limit: LIMIT }),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => lastPage.nextPage,
});
```

```jsx
// 가져온 데이터로 화면에 그려줍니다.
{
    likesPosts?.pages.length === 0 ? (
        <div className="flex flex-col items-center justify-center py-20 text-gray-400">
            <FaRegCommentDots className="text-6xl mb-4" />
            <p className="text-lg font-semibold mb-2">아직 게시글이 없습니다</p>
        </div>
    ) : (
    <div className="flex flex-col gap-4 px-4">
        {likesPosts?.pages.map((page) =>
            page.data.map((post: LikesPostTypes) => (
                <Link href={`/community/${post.postId}`} key={post.postId}>
                    <MyActivityListItem post={post.post} />
                </Link>
            )),
        )}
        {isFetchingNextPage ? (
            <div className="text-center py-4">더 많은 게시글을 불러오는 중...</div>
        ) : hasNextPage ? (
            <>
                <div className="h-12"></div>
                <div ref={ref}></div>
                <div className="h-18"></div>
            </>
        ) : null}
    </div>
    )
}
```

</details>

<details>
<summary>개최한 챌린지, 참여한 챌린지 확인</summary>

```jsx
// 참여한 챌린지와 개최한 챌린지 페이지로 이동할 수 있습니다.
<div className="flex items-center">
    <Link href="/mypage/challenges/me" className="w-full flex gap-2 justify-center items-center h-6">
        <p className="text-[14px] ">참여한 챌린지</p>
        <div className="w-5 h-5 flex justify-center items-center">
            <ArrowRight />
        </div>
    </Link>
    <div className="bg-white/20 w-[1px] h-3"></div>
    <Link href="/mypage/challenges/owner" className="w-full flex gap-2 justify-center items-center h-6">
        <p className="text-[14px] ">개최한 챌린지</p>
        <div className="w-5 h-5 flex justify-center items-center">
            <ArrowRight />
        </div>
    </Link>
</div>
```

```typescript
// 참여하거나 개최한 챌린지도 무한스크롤을 위해 useInfiniteQuery를 사용합니다.
const {
    data: challenges,
    isPending,
    isFetching,
    fetchNextPage,
    hasNextPage,
} = useInfiniteQuery({
    queryKey: ['challenges', 'owner', 'run'],
    queryFn: ({ pageParam }) => api.challenge.getPaginatedOwnerChallenges({ page: pageParam, limit: LIMIT }),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => lastPage.nextPage,
});
```

```jsx
// 가져온 데이터로 화면에 그려줍니다.
<>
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
<summary>체중 변화 추이 그래프</summary>

[이곳](https://github.com/naebaecam-react-05-final-a02/final-project/wiki/Dashboard#-code)에서 확인 가능합니다.

</details>


### 📷 View
<details>
<summary>마이 페이지</summary>
<img src="https://github.com/user-attachments/assets/f94385d5-32b3-46e9-800d-d6069f496f8f" />
</details>

<details>
<summary>프로필 수정</summary>
<img src="https://github.com/user-attachments/assets/f8b65d0b-b12a-4455-9423-c648b30d6708" />
</details>

<details>
<summary>내 활동 확인</summary>
<img src="https://github.com/user-attachments/assets/e753f387-f0a8-43c2-a65e-10293660a9a6" />
</details>