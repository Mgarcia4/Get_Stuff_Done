<script>
    import {onMount} from 'svelte'

    let todoItem = $state('');
    let todoList = $state([]);

    // store items to storedList
    onMount(() => {
        let storedList = localStorage.getItem("storedList");
        if (storedList) {
            todoList = (JSON.parse(storedList));
        }
    })

    function updateList() {
        return localStorage.setItem("storedList", JSON.stringify(todoList));
    }

    // add todoItem to todoList
    function addItem(event) {
        event.preventDefault();
        if (todoItem.trim().length === 0) {
            return;
        }
        todoList = [...todoList, {
            text: todoItem,
            done: false,
            fail: false
        }]
        updateList();
        todoItem = '';
    }

    // remove todoItem from todoList
    function removeItem(index) {
        todoList.splice(index,1);
        updateList();
    }

    // clear items from todoList
    function clearDone() {
        todoList = todoList.filter(item => !item.done);
        updateLi 
    }

    function clearFail() {
        todoList = todoList.filter(item => !item.fail);
        updateLi 
    }

    function clearALL() {
        todoList = '';
        localStorage.clear();
    }

</script>

    <form onsubmit={addItem}>
        <input type="text" bind:value={todoItem}>
        <button type="submit">Add+</button>
    </form>

    <div class="todo-list">
        <ul>
            {#each todoList as item, index}
                <li>
                    <input type="checkbox" class="done" bind:checked={item.done} disabled={item.fail} onchange={updateList}>
                    <input type="checkbox" class="fail" bind:checked={item.fail} disabled={item.done} onchange={updateList}>
                    <span class:done={item.done}><span class:fail={item.fail}>{item.text}</span></span>
                    <button type="button" onclick={() => removeItem(index)}>&empty;</button>
                </li>
            {/each}
        </ul>
    </div>

    <div class="clear">
        {#if todoList.length > 0}
        <button class="clearDone" onclick={clearDone}>Clear Done &check;</button>
        {:else}
        <button class="clearDone" disabled>Clear Done &check;</button>
        {/if}

        {#if todoList.length > 0}
        <button class="clearFail" onclick={clearFail}>Clear Failed &cross;</button>
        {:else}
        <button class="clearFail" disabled>Clear Failed &cross;</button>
        {/if}

        {#if todoList.length > 0}
        <button class="clearALL" onclick={clearALL}>Clear All !</button>
        {:else}
        <button class="clearALL" disabled>Clear All !</button>
        {/if}
    </div>

<style>

    button[type="submit"] {
        height: 30px;

        &:hover {
            transform: translateY(-2px);
            transition: 200ms;
        }

        &:active {
            transform: translateY(4px);
            transition: 200ms;
        }
    }

    ul {
        list-style: none;
    }

    input[type="checkbox"] {
        height: 20px;
        width: 20px;
    }

    li {
        span.done {
            font-weight: bold;
        }

        span.fail {
            text-decoration: line-through;
        }
    }

    input[type="checkbox"].done {
        accent-color: green;

        &:hover {
            accent-color: lightgreen;
            transform: translateY(-2px);
            transition: 200ms;
        }

        &:active {
            accent-color: darkgreen;
            transform: translateY(4px);
            transition: 200ms;
        }
    }

    input[type="checkbox"].fail {
        accent-color: red;

        &:hover {
            accent-color: rgb(255, 144, 144);
            transform: translateY(-2px);
            transition: 200ms;
        }

        &:active {
            accent-color: darkred;
            transform: translateY(4px);
            transition: 200ms;
        }
    }

    input[type="text"] {
        font-family: "Science Gothic", sans-serif;
        font-optical-sizing: auto;
        font-style: normal;
        font-variation-settings:
        "slnt" 0,
        "wdth" 100,
        "CTRS" 0;
        font-size: .8em;
    }

    button[type="button"] {
        &:hover {
            background-color: darkred;
            color: white;
            transform: translateY(-2px);
            transition: 200ms;
        }

        &:active {
            background-color: black;
            transform: translateY(4px);
            transition: 200ms;
        }
    }

    button[type="submit"] {
        font-family: "Science Gothic", sans-serif;
        font-optical-sizing: auto;
        font-style: normal;
        font-variation-settings:
        "slnt" 0,
        "wdth" 100,
        "CTRS" 0;
        font-size: .8em;
    }

    form, .todo-list, .clear {
        margin-left: 10vw;
        font-size: 1.6em;
    }

    .clearDone, .clearFail, .clearALL {
        font-family: "Science Gothic", sans-serif;
        font-optical-sizing: auto;
        font-style: normal;
        font-variation-settings:
        "slnt" 0,
        "wdth" 100,
        "CTRS" 0;
        font-size: .8em;

        &:hover {
            transform: translateY(-2px);
            transition: 200ms;
        }

        &:active {
            transform: translateY(4px);
            transition: 200ms;
            color: white;
        }

        &:disabled {
            opacity: 0;
        }
    }

    .clearDone {
        background-color: lightgreen;

        &:active {
            background-color: darkgreen;
        }
    }

    .clearFail {
            background-color: red;

        &:active {
            background-color: darkred;
        }
    }

    .clearALL {
        background-color: gray;
        color: white;

        &:active {
            background-color: black;
        }
    }
</style>