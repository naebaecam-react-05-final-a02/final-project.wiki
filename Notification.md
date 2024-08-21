## 🔔 알림

**알림** 기능은 사용자에게 중요한 정보를 실시간으로 전달합니다. <br/>
이를 통해 사용자는 중요한 일이나 업데이트를 놓치지 않고 즉시 확인할 수 있습니다. 

### ⚙ 기능

1. **챌린지 시작 전 알림**
   - 참여한 챌린지가 시작되기 하루 전 오후 9시에 사용자에게 알림을 보냅니다. <br/> 사용자는 챌린지의 시작 시간을 놓치지 않고 준비할 수 있습니다.

2. **식단 기록 알림**
   - 식단 기록을 정기적으로 입력하는 것은 중요합니다. <br/> 식단 기록 알림을 통해 사용자가 식단을 기록하도록 상기시킵니다.

3. **운동 기록 알림**
   - 오늘 하루 운동 기록을 입력하지 않은 경우, <br/> 사용자가 운동 기록을 입력하도록 유도하는 알림을 보냅니다.

4. **챌린지 인증 알림**
   - 챌린지 진행 중 인증을 하지 않은 경우, 잊지않도록 사용자에게 알림을 보냅니다.

5. **댓글 및 답변 알림**
   - 사용자 게시물에 대한 댓글이나 답변이 있을 때, 해당 게시물의 새로운 활동에 대해 알림을 보냅니다.

### 🚀 자동화 및 실시간 업데이트

- **자동화**: 알림 기능은 Supabase의 Edge Functions와 cron job을 이용하여 자동으로 처리됩니다. <br/>이러한 자동화는 정해진 시간에 알림을 보내거나 특정 조건이 충족될 때 알림을 생성합니다.

- **실시간 알림**: 알림은 Supabase의 Realtime 기능을 사용하여 실시간으로 전송됩니다. <br/> 사용자는 알림을 클릭하면 해당 알림에 적합한 페이지로 바로 이동할 수 있습니다.


### 💻 Code - Edge Functions
- supabase의 Edge Functions과 cron job을 사용해 자동으로 실행되는 함수입니다.

```typescript
// deno를 사용해서 환경변수를 가져옵니다.
const supabaseUrl = Deno.env.get('SUPABASE_URL') as string;
const supabaseKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') as string;
```

<details>
<summary>챌린지 시작 하루 전 알림</summary>

```typescript
Deno.serve(async () => {
  try {
    const supabase = createClient(supabaseUrl, supabaseKey);

    // UTC 시간이 기준이기 때문에 9시간을 더해줘서 한국 시간으로 만듭니다.
    const today = new Date(Date.now() + 9 * 60 * 60 * 1000);
    today.setDate(today.getDate() + 1);
    // 다음 날 날짜를 구합니다.
    const yesterdayStr = today.toISOString().split('T')[0];
    console.log('Yesterday___', yesterdayStr);

    const { data: challenges, error } = await supabase
      .from('challenges')
      .select('*,participants:challengeParticipants(*)')
      .eq('startDate', yesterdayStr);

    if (error) {
      console.log(error);
      return new Response(JSON.stringify({ error }), { status: 500, headers: { 'Content-Type': 'application/json' } });
    }

    const promises = challenges.flatMap((challenge: any) => {
      return challenge.participants.map((participant: any) => {
        return supabase
          .from('notifications')
          .insert({
            createdAt: new Date(),
            idForURL: challenge.id,
            targetUserId: participant.userId,
            isRead: false,
            type: 'challenge',
            category: 'pre-start',
          })
          .select('id');
      });
    });

    const results = await Promise.all(promises);
    console.log('results___', results);

    return new Response(JSON.stringify({ message: 'Challenges updated successfully', results }), {
      headers: { 'Content-Type': 'application/json' },
    });
  } catch (error) {
    console.log(error);
    return new Response(JSON.stringify({ error }), { status: 500, headers: { 'Content-Type': 'application/json' } });
  }
});
```

</details>

<details>
<summary>챌린지 인증 알림</summary>

```typescript
Deno.serve(async () => {
  try {
    const supabase = createClient(supabaseUrl, supabaseKey);

    const today = new Date(Date.now() + 9 * 60 * 60 * 1000);
    // today.setDate(today.getDate() + 1);
    const todayStr = today.toISOString().split('T')[0];
    console.log('TODAY___', todayStr);

    const { data: paritipants } = await supabase
      .from('challengeParticipants')
      .select('*,challenges(title, isProgress)');

    console.log('Paritipants___', paritipants);

    if (!paritipants || !paritipants.length) {
      return;
    }
    const filterParticipatns = paritipants.filter((paritipant: any) => paritipant.challenges.isProgress === 'RUN');

    const verificationPromises = filterParticipatns.map((paritipant: any) =>
      supabase
        .from('challengeVerify')
        .select('*')
        .match({ userId: paritipant.userId, challengeId: paritipant.challengeId })
        .gte('date', todayStr),
    );

    const verificationResults = await Promise.all(verificationPromises);
    console.log('Verification Results___', verificationResults);

    const notificationsPromises = filterParticipatns
      .filter((_: any, idx: number) => !verificationResults[idx]?.data?.length)
      .map((paritipant: any) => {
        return supabase.from('notifications').insert({
          createdAt: new Date(),
          idForURL: paritipant.challengeId,
          targetUserId: paritipant.userId,
          isRead: false,
          type: 'challenge',
          category: 'verification',
        });
      });

    const notificationsResults = await Promise.all(notificationsPromises);
    console.log('Notifications Results___', notificationsResults);

    return new Response(JSON.stringify({ message: 'Challenges updated successfully', notificationsResults }), {
      headers: { 'Content-Type': 'application/json' },
    });
  } catch (error) {
    console.log(error);
    return new Response(JSON.stringify({ error }), { status: 500, headers: { 'Content-Type': 'application/json' } });
  }
});
```

</details>

<details>
<summary>식단 기록 알림</summary>

```typescript
Deno.serve(async () => {
  try {
    const today = new Date(Date.now() + 9 * 60 * 60 * 1000);
    // today.setDate(today.getDate() + 1);
    const todayStr = today.toISOString().split('T')[0];
    console.log('TODAY___', todayStr);
    const supabase = createClient(supabaseUrl, supabaseKey);

    const { data: users } = await supabase.from('users').select('id');
    console.log('RESPONSE___', users);

    if (!users || users.length === 0) {
      return;
    }

    const dietsPromises = users.map((user: any) =>
      supabase.from('diets').select('*').eq('userId', user.id).gte('date', todayStr),
    );
    const results = await Promise.all(dietsPromises);

    console.log('DietsPromises Results___', results);

    const insertDietNotifications = users
      .filter((_: any, idx: number) => !results[idx]?.data?.length)
      .map((user: any) =>
        supabase.from('notifications').insert({
          createdAt: new Date(),
          idForURL: null,
          targetUserId: user.id,
          isRead: false,
          type: 'dashboard',
          category: 'diet',
        }),
      );

    const insertDietNotificationsResults = await Promise.all(insertDietNotifications);
    console.log('InsertDietNotifications Results___', insertDietNotificationsResults);

    return new Response(JSON.stringify({ message: 'Challenges updated successfully', results }), {
      headers: { 'Content-Type': 'application/json' },
    });
  } catch (error) {
    console.log(error);
    return new Response(JSON.stringify({ error }), { status: 500, headers: { 'Content-Type': 'application/json' } });
  }
});
```

</details>

<details>
<summary>운동 기록 알림</summary>

```typescript
Deno.serve(async () => {
  try {
    const today = new Date(Date.now() + 9 * 60 * 60 * 1000);
    // today.setDate(today.getDate() + 1);
    const todayStr = today.toISOString().split('T')[0];
    const supabase = createClient(supabaseUrl, supabaseKey);

    const { data: users } = await supabase.from('users').select('id');
    console.log('RESPONSE___', users);

    if (!users || users.length === 0) {
      return;
    }

    const exercisesPromises = users.map((user: any) =>
      supabase.from('exercises').select('*').eq('userId', user.id).gte('date', todayStr),
    );
    const results = await Promise.all(exercisesPromises);

    console.log('ExercisesPromises Results___', results);

    const insertExerciseNotifications = users
      .filter((_: any, idx: number) => !results[idx]?.data?.length)
      .map((user: any) =>
        supabase.from('notifications').insert({
          createdAt: new Date(),
          idForURL: null,
          targetUserId: user.id,
          isRead: false,
          type: 'dashboard',
          category: 'exercise',
        }),
      );

    const insertExerciseNotificationsResults = await Promise.all(insertExerciseNotifications);
    console.log('Insert Exercise Notifications Results___', insertExerciseNotificationsResults);

    return new Response(JSON.stringify({ message: 'Challenges updated successfully', results }), {
      headers: { 'Content-Type': 'application/json' },
    });
  } catch (error) {
    console.log(error);
    return new Response(JSON.stringify({ error }), { status: 500, headers: { 'Content-Type': 'application/json' } });
  }
});
```

</details>

<details>
<summary>챌린지 상태 변경</summary>

```typescript
Deno.serve(async () => {
  try {
    const supabase = createClient(supabaseUrl, supabaseKey);

    const today = new Date(Date.now() + 9 * 60 * 60 * 1000);
    const todayStr = today.toISOString().split('T')[0];
    console.log('Today___', todayStr);
    const { data: challenges, error } = await supabase.from('challenges').select('id,startDate,endDate,isProgress');

    if (error) {
      console.log(error);
      return new Response(JSON.stringify({ error }), { status: 500, headers: { 'Content-Type': 'application/json' } });
    }

    console.log('Challenge___', challenges);

    const promises = challenges.map((challenge: any) => {
      let isProgress = challenge.isProgress;

      // "LF"|"RUN"|"END"
      if (challenge.endDate < todayStr) {
        // 시작일 상관없고
        // 종료일이 오늘보다 작다면 끝난 챌린지
        isProgress = 'END';
      } else if (challenge.startDate <= todayStr && challenge.endDate >= todayStr) {
        // 시작일이 오늘과 같거나 이전이고
        // 종료일이 오늘과 같거나 더 크면 진행 중인 챌린지
        isProgress = 'RUN';
      } else if (challenge.startDate > todayStr) {
        isProgress = 'LF';
      }
      console.log(
        `${challenge.id} prev isProgress: ${challenge.isProgress}->${isProgress} startDate: ${challenge.startDate}, endDate: ${challenge.endDate}`,
      );
      return supabase.from('challenges').update({ isProgress }).eq('id', challenge.id).select('id, isProgress');
    });

    const results = await Promise.all(promises);
    console.log('results___', results);

    return new Response(JSON.stringify({ message: 'Challenges updated successfully', results }), {
      headers: { 'Content-Type': 'application/json' },
    });
  } catch (error) {
    console.log(error);
    return new Response(JSON.stringify({ error }), { status: 500, headers: { 'Content-Type': 'application/json' } });
  }
});
```

</details>

<details>
<summary>cron job</summary>

- cron job은 함수 url과 시간 외에는 똑같습니다.

```sql
select
  cron.schedule(
    'sendChallengeReminder',
    '0 12 * * *', -- utc 기준이기 때문에 '0 0 * * *' 으로 한다면 오전 9시에 실행됩니다. 따라서 12시간을 더해 오후 9시에 실행되도록 합니다
    $$
    select
      net.http_post(
          url := 'https://abijrjpibayqrzanhqcq.supabase.co/functions/v1/sendChallengeReminder',
          headers := '{"Content-Type": "application/json", "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImFiaWpyanBpYmF5cXJ6YW5ocWNxIiwicm9sZSI6ImFub24iLCJpYXQiOjE3MjExMTU5MjUsImV4cCI6MjAzNjY5MTkyNX0.EI6nptHM_UWUd0ezYKVZHric9YwoFWDU4p_gKO2MTp0"}'::jsonb,
          body := concat('{"time": "', now(), '"}')::jsonb
      );
    $$
  );
```

</details>

### 💻 Code

<details>
<summary>실시간 알림</summary>

```typescript
// notifications 테이블의 모든 이벤트를 구독해 실시간 알림을 받습니다.
useEffect(() => {
    if (!user) return;

    const channels = supabase
        .channel('notifications')
        .on(
            'postgres_changes',
            { event: '*', schema: 'public', table: 'notifications', filter: `targetUserId=eq.${user.id}` },
            (payload) => {
                // 이벤트를 받으면 notifications 쿼리를 무효화해 다시 받아오도록 합니다.
                queryClient.invalidateQueries({ queryKey: ['notifications'] });
            },
        )
        .subscribe();
    return () => {
        channels.unsubscribe();
    };
}, [user, supabase]);
```

```JSX
// notifications의 길이가 0보다 크다면, 즉 알림이 있다면 표시해서 사용자가 즉각적으로 알 수 있게 해줍니다.
<>
    <div className="relative select-none">
        {isOpen && (
            <>
                <div className="fixed inset-0 bg-black/70 bg-opacity-50 z-10" onClick={() => setIsOpen(false)} />
                <ModalNotifications notifications={notifications} onClose={() => setIsOpen(false)} />
            </>
        )}
        {notifications && notifications?.length > 0 && (
            <div className="absolute rounded-full size-[6px] bg-primary-100 top-2 right-2 z-10" />
        )}
        <IconButton onClick={() => setIsOpen(true)}>
            <NotificationSVG className="cursor-not-allowed" />
        </IconButton>
    </div>
</>
```

```typescript
// 유저는 알림을 읽음처리 했는지 관심이없고 이동에 관심을 둔다고 생각하여
// 읽음처리를 해주는건 비동기로 처리하고 바로 이동할 수 있도록 해줍니다.
const handleRoute = async (nid: number, notification: NotificationWithCategory, idForURL: string | null) => {
    await notificationIsRead(nid);
    router.push(makeNotificationLink(notification, idForURL));
};
```

```typescript
// type 과 category에 따라서 적절한 url을 만들어줍니다.
export const makeNotificationLink = ({ type, category }: NotificationWithCategory, id: string | null): string => {
  const baseURLs = {
    challenge: '/challenges',
    community: '/community',
  };

  switch (type) {
    case 'challenge':
      switch (category) {
        case 'verification':
          return `${baseURLs[type]}/${id}/verification/list`;
        case 'pre-start':
          return `${baseURLs[type]}/${id}/detail`;
        default:
          throw new Error('Invalid challenge notification category');
      }

    case 'community':
      switch (category) {
        case 'comment':
        case 'reply':
          return `${baseURLs[type]}/${id}`;
        case 'following':
          return `/mypage`;
        default:
          throw new Error('Invalid community notification category');
      }

    case 'dashboard':
      switch (category) {
        case 'diet':
          return '/diets';
        case 'exercise':
          return '/exercises';
        case 'weight':
          return '/weight';
        default:
          throw new Error('Invalid dashboard notification category');
      }
    default:
      throw new Error('Invalid notification type');
  }
};
```

```JSX
// 알림 모달에서는 최대 5개 까지의 알림을 보여주며 알림을 클릭 시
// 적절한 곳으로 이동할 수 있습니다.
<ul className="flex flex-col gap-y-2 text-xs flex-1 text-white">
    {notifications.slice(0, 5).map(({ id, type, category, createdAt, idForURL }) => (
        <li
            onClick={() => {
                handleRoute(id, { type, category } as NotificationWithCategory, idForURL);
            }}
            key={id}
            className="flex gap-x-2 items-center border-gradient-noti py-2 cursor-pointer hover:bg-white/5 px-2 rounded"
        >
            <NotificationChip type={notificationTypeConverter(type)} />

            <div className="flex-1 whitespace-normal ">
                <NotificationText notification={{ type, category } as NotificationWithCategory} id={idForURL} />
            </div>
        </li>
    ))}
</ul>
```

</details>

<details>
<summary>알림 전체 삭제</summary>

```typescript
// 낙관적 업데이트로 유저는 바로 알림이 전체 삭제되는걸 볼 수 있습니다.
export const useNotificationsIsRead = () =>
    useMutation({
        ...notificationsMutationOptions.notificationsIsRead,
        onMutate: async () => {
            await queryClient.cancelQueries({ queryKey: notificationsQueryKeys.all });
            const prev = queryClient.getQueryData(notificationsQueryKeys.all);
            queryClient.setQueryData(notificationsQueryKeys.all, () => {
                return [];
            });
            return { prev };
        },
        onError: (error, _, context) => {
            console.error('Failed to update notifications isRead', error);
            queryClient.setQueryData(notificationsQueryKeys.all, context?.prev);
        },
        onSettled: () => {
            queryClient.invalidateQueries({ queryKey: notificationsQueryKeys.all });
        },
    });
```

```typescript
// 전체 알림 읽음 처리
const { mutate: notificationsIsRead } = useNotificationsIsRead();

// 알림처리 핸들러
const handleClear = async () => {
    const yes = await modal.confirm(['전체 알림을 삭제하시겠습니까?']);
    if (!yes) return null;

    notificationsIsRead(undefined, {
        onSuccess: async () => {
            await modal.alert(['전체 알림이 삭제 되었습니다.']);
        },
    });
};
```

</details>

### 📷 View
<details>
<summary>실시간 알림</summary>

<img src="https://github.com/user-attachments/assets/68305734-5867-4443-b4f5-dd925d0e889b" />

</details>

<details>
<summary>알림 클릭 후 이동 (1)</summary>

<img src="https://github.com/user-attachments/assets/5b9479ab-3789-4a16-b406-528849b35c95" />

</details>

<details>
<summary>알림 클릭 후 이동 (2)</summary>

<img src="https://github.com/user-attachments/assets/689d5685-a98e-4d90-9f51-eb1bb8bb1db3" />

</details>

<details>
<summary>알림 목록 페이지</summary>

<img src="https://github.com/user-attachments/assets/8b335c3a-4cc3-4425-920a-f047f066b529" />

</details>