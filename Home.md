import React from 'react';
import { Provider } from 'react-redux';
import { configureStore } from '@reduxjs/toolkit';
import tableReducer from './state/tableSlice';
import { TableProvider } from './state/TableContext';
import NotificationsTable from './components/NotificationsTable/NotificationsTable';
import './App.css';

const store = configureStore({
  reducer: {
    table: tableReducer,
  },
});

const App: React.FC = () => {
  return (
    <Provider store={store}>
      <TableProvider>
        <div className="App">
          <NotificationsTable />
        </div>
      </TableProvider>
    </Provider>
  );
};

export default App;
