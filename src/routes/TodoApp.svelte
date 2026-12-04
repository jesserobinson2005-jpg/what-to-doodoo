<script>
    import {onMount} from 'svelte';
     let todoItem = $state('');
    let todoList = $state([]);
    let storedList;

    onMount(() => {
        storedList = localStorage.getItem('storedList');
        if (storedList) {
            todoList = JSON.parse(storedList);
        }
    })

    function updateStorage() {
     return storedList = localStorage.setItem('storedList', JSON.stringify(todoList));
    }

    function addItem(event) {
        event.preventDefault();

        if (!todoItem.trim()) return;

    todoList = [...todoList, {
            text: todoItem,
            done:  false
        }];

        todoItem = '';
        updateStorage();
    }

    let doneList = $derived(todoList.filter(item => item.done));

    function removeItem(index) {
        todoList.splice(index,1);
        updateStorage();
    }

</script>


<form onsubmit={addItem}>
        <input type="text" name="todo-item" id="todo-item" bind:value={todoItem} >
    <button type="submit">Add Item</button>
</form>

<p>{doneList.length} of {todoList.length} done</p>

<div class="todo-list">
    <ul>
        {#each todoList as item, index}
            {#if !item.done}
                <li>
                    <input type="checkbox" bind:checked={item.done} onchange={updateStorage}>
                    <span class:done={item.done}>{item.text}</span>
                    <button type="button" onclick={() => removeItem(index)}>x</button>
                </li>
            {/if}
        {/each}
    </ul>
</div>

{#if doneList.length > 0}
    <div class="done-list">
        <h2>Done Items</h2>
    <ul>
            {#each todoList as item, index}
                {#if item.done}
                    <li>
                        <input type="checkbox" bind:checked={item.done} onchange={updateStorage}>
                        <span class:done={item.done}>{item.text}</span>
                        <button type="button" onclick={() => removeItem(index)}>x</button>
                    </li>
                {/if}
            {/each}
        </ul>
    </div>
{/if}


<style>
    ul {
        list-style: none;
      margin: 0;
        padding: 0;
    }
    .done {
        color: #595959;
     text-decoration: line-through;
    }
</style>