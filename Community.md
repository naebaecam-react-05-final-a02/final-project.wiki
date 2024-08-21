## 💬 커뮤니티

**커뮤니티**는 사용자들이 서로 소통하고, 정보를 공유하며, 의견을 교환할 수 있는 다양한 기능을 제공합니다. <br/>
여기서 사용자들은 자유롭게 글을 작성하고, 질문하고 답변하며, 투표에 참여하고, 서로의 콘텐츠에 반응할 수 있습니다.

### ⚙ 기능

1. **다양한 게시판**
   - 정보 공유 게시판: 운동, 식단 관련된 유용한 정보와 팁을 공유하고 습득할 수 있습니다.
   - 자유 게시판: 다양한 주제로 자유롭게 소통하고 의견을 나눌 수 있습니다.
   - Q&A 게시판: 질문을 올리고 다른 사용자들의 답변을 받을 수 있습니다.

2. **투표 시스템**
   - 중요한 결정이나 의견 수렴이 필요한 주제에 대해 투표에 참여할 수 있습니다.
   - 투표는 어드민 계정만 생성할 수 있습니다.

3. **반응 및 피드백**
   - 좋아요/싫어요 기능: 게시물이나 댓글에 대한 빠른 피드백을 제공할 수 있습니다.
   - 댓글 기능: 게시물에 대해 더 자세한 의견을 나누고 토론할 수 있습니다.

### 💻 Code

<details>
<summary>게시글 목록 및 항목 조회</summary>

```typescript
// 서버 사이드에서 초기 게시글 데이터를 가져오는 함수
export async function getInitialPosts(
  category: string = '전체',
  page: number = 1,
  limit: number = 6
): Promise<PostsResponse | undefined> {
  const supabase = createClient();
  // 사용자 인증 및 데이터베이스 쿼리 로직
  // ...

  return {
    data: processedData,
    latestVotePost,
    page,
    limit,
    totalCount: count || 0,
  };
}

// 클라이언트 사이드에서 무한 스크롤을 위한 훅
export const useGetCommunityPosts = ({ category, categories, initialData }: UseGetCommunityPostsProps) => {
  const queryClient = useQueryClient();

  const query = useInfiniteQuery<PostsResponse, Error>({
    queryKey: communityQueryKeys.posts(category),
    // 쿼리 옵션 및 초기 데이터 설정
    // ...
  });

  // 카테고리 데이터 프리패치 함수
  const fetchCategoryData = async () => {
    // 프리패치 로직
  };

  return {
    ...query,
    fetchCategoryData,
  };
};
```

</details>

<details>
<summary>게시글 목록 등록</summary>

```typescript
const CommunityPostForm = () => {
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');
  const [selectedCategory, setSelectedCategory] = useState('');
  const [selectedTags, setSelectedTags] = useState<string[]>([]);

  const handleSubmit = async (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const postData = { title, content, category: selectedCategory, tags: selectedTags };
    if (validateCommunityPost(postData)) {
      try {
        await createPost(postData);
        // 투표 게시글 처리 로직
        modal.alert(['게시글이 등록되었습니다.']);
        levelUp({ exp: 5 });
        route.push('/community');
      } catch (error) {
        console.error('게시글 등록 실패:', error);
      }
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <Input label="제목" value={title} onChange={handleTitleChange} />
      <Input label="카테고리" value={selectedCategory} onChange={handleCategoryChange} />
      {/* 태그 선택 UI */}
      <CommunityPostEditor onContentChange={handleContentChange} />
      <Button type="submit">등록하기</Button>
    </form>
  );
};
```

<summary>텍스트 에디터</summary>
```typescript
const CommunityPostEditor = ({ onContentChange, initialContent = '' }) => {
  const editor = useEditor({
    extensions: [StarterKit, Placeholder, Image, CharacterCount],
    content: initialContent,
    onUpdate: ({ editor }) => {
      const content = editor.getHTML();
      const isValid = editor.storage.characterCount.characters() <= MAX_CHARACTERS;
      onContentChange(content, isValid, editor);
    },
  });

  return (
    <div className="editor-container">
      <MenuBar editor={editor} />
      <EditorContent editor={editor} />
      <div className="character-count">
        {editor?.storage.characterCount.characters() ?? 0}/{MAX_CHARACTERS}
      </div>
    </div>
  );
};
```
</details>
<details>
<summary>투표 기능</summary>

```typescript
const VoteSection = ({ postId }) => {
  const [selectedOption, setSelectedOption] = useState(null);
  const { data: voteData } = useGetVotes(postId);
  const { mutate: updateVote } = useUpdateVote();

  const handleVote = () => {
    if (!selectedOption) return;
    const updatedItems = voteData.items.map(item => ({
      ...item,
      votes: item.text === selectedOption ? item.votes + 1 : item.votes,
    }));
    updateVote({ postId, items: updatedItems, selectedOption });
  };

  return (
    <div>
      <VoteResult items={voteData.items} selectedOption={selectedOption} onSelect={setSelectedOption} />
      <Button onClick={handleVote}>투표하기</Button>
    </div>
  );
};

```
</details>
<details>
<summary>Q&A 채택 기능</summary>

```typescript
const QASection = ({ answers, postId, isAuthor, onAcceptAnswer }) => {
  return (
    <div>
      {answers.map((answer) => (
        <AnswerItem
          key={answer.id}
          answer={answer}
          postId={postId}
          isAuthor={isAuthor}
          onAcceptAnswer={onAcceptAnswer}
        />
      ))}
    </div>
  );
};

const AnswerItem = ({ answer, postId, isAuthor, onAcceptAnswer }) => {
  const { mutate: toggleLike } = useToggleQAAnswerLike();

  return (
    <div>
      <div>{answer.content}</div>
      <Button onClick={() => toggleLike({ id: answer.id, postId })}>
        좋아요 {answer.likeCount}
      </Button>
      {isAuthor && <Button onClick={() => onAcceptAnswer(answer.id)}>채택하기</Button>}
    </div>
  );
};

```
</details>

### 📷 View
<details>
<summary>커뮤니티 리스트</summary>
<img src="https://github.com/user-attachments/assets/425b70b9-7c50-44dd-8572-767a9c54864e" />
</details>

<details>
<summary>커뮤니티 작성 페이지</summary>
<img src="https://github.com/user-attachments/assets/25b5b0af-6689-45e1-b5d2-33c041ec7ec8" />
</details>

<details>
<summary>커뮤니티 투표 페이지</summary>
<img src="https://github.com/user-attachments/assets/3a865217-55c9-4493-a0df-ca7560d85cd0" />
</details>

<details>
<summary>커뮤니티 질의응답 페이지</summary>
<img src="https://github.com/user-attachments/assets/9aa49b75-6386-4ad9-ada6-d2db9043a2ff" />
</details>
