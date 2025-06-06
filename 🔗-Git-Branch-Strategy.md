<h2>1️⃣ Branch strategy</h2>
<ul>
  <li><strong>Git Flow</strong>를 기반으로 한다.</li>
  <li><strong>branch</strong>명은 아래의 convention대로 진행한다.
  <pre><code class="language-markdown">&lt;type&gt;/&lt;#issue번호&gt; 형태로 작성</code></pre></li>
  <ul>
    <li>예: <code>feat/#1</code>, <code>bug/#12</code>, <code>style/#7</code></li>
  </ul>
</ul>

![image](https://github.com/user-attachments/assets/861da6c7-d6f8-401d-a1d4-b3ef5e4133c8)
<br>
<br>

---
<h2>2️⃣ Merge strategy</h2>
<ul>
  <li><strong>feature → dev</strong>:</li>
  <ul>
    <li>로컬에서 <code>git rebase -i HEAD~N</code>으로 squash 수행</li>
    <li>
      옵션표:
      <table border="1">
        <thead>
          <tr>
            <th>옵션</th>
            <th>설명</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>pick</td>
            <td>그대로 사용</td>
          </tr>
          <tr>
            <td>reword</td>
            <td>메시지만 수정</td>
          </tr>
          <tr>
            <td>edit</td>
            <td>커밋 자체 수정 가능</td>
          </tr>
          <tr>
            <td>squash</td>
            <td>이전 pick 커밋에 합침 (메시지는 병합됨)</td>
          </tr>
          <tr>
            <td>fixup</td>
            <td>이전 pick 커밋에 합침 (메시지는 버림)</td>
          </tr>
        </tbody>
      </table>
    </li>
    <li>PR에서는 create merge를 사용하여 분기 표시</li>
  </ul>

  <li><strong>dev → main</strong>:</li>
  <ul>
    <li>Rebase and Merge 전략 사용</li>
  </ul>
</ul>
